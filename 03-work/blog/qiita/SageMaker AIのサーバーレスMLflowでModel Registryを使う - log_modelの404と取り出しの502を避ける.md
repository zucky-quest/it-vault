---
title: SageMaker AI のサーバーレス MLflow で Model Registry を使う - log_model の 404 と、取り出しの 502 を避ける
emoji: 📦
type: tech
topics:
  - SageMaker
  - MLflow
  - MLOps
  - AWS
  - Python
published: false
url: https://qiita.com/zucky-quest/items/6bf6ae9fb03d45b177d5
---
## TL;DR

- SageMaker AI のサーバーレス MLflow（MLflow App）で、学習したモデルを Model Registry に登録し、推論のときに取り出す構成を作りました。タスクのロールには、artifact store の S3 の権限を付けない方針です
- **`mlflow.pyfunc.log_model` は HTTP 404 で失敗しました。** 署名付き URL でのアップロードが、run の artifact にしか対応していないためです。モデルを手元に保存して run の artifact に上げ、`create_model_version` で版を作る形にしました
- **取り出しの API（`GET /model-versions/get-artifact`）は、応答が 3〜5MB を超えると HTTP 502 になります。** 検証環境のモデルは 100KB 未満で通っていて、本番のモデル（約 27MB）で初めて分かりました
- 回避策は、**署名付き URL を発行する API（`POST /api/2.0/mlflow/artifacts/presigned-download-url`）で取り出す**ことです。50MB でも 0.8 秒で取り出せ、呼ぶ側に S3 の権限も要りません
- 学びは、**小さいモデルの検証環境では上限に当たらない**ことです。取り出しまで、本番と同じ大きさで確かめます

## この記事の対象読者

- SageMaker AI のサーバーレス MLflow（MLflow App）を使っている方、使おうとしている方
- S3 の権限を絞ったロールから、MLflow の Model Registry を使いたい方
- MLflow 3 の `log_model` で、署名付き URL のアップロードが失敗して困っている方

## 環境

- SageMaker AI のサーバーレス MLflow（MLflow App。MLflow 3.16.0）
- sagemaker-mlflow 0.5.0（MLflow から App を呼ぶプラグイン）。署名付き URL でのアップロード（`SAGEMAKER_PRESIGNED_URL_UPLOAD_ENABLED=true`）を使う
- 学習と推論は ECS のタスク。タスクのロールに付けるのは、App を呼ぶ権限（`sagemaker:CallMlflowAppApi`）だけ
- モデルは LightGBM を中心に、説明器やキャリブレーションをまとめた dict を pickle にしたもの

## 背景：S3 の権限を付けずに、Registry を使いたい

学習が終わったら、モデルを MLflow の Model Registry に版として登録し、推論のときは Registry の版を取り出して使う。こういう構成を作りました。

MLflow App の artifact store は S3 です。ただ、学習と推論のタスクのロールには、その S3 の直接の権限を付けない方針にしました。App を呼ぶ権限だけで、登録も取り出しも済ませたかったからです。

sagemaker-mlflow には、App が発行する署名付き URL で artifact を上げる仕組みがあり、これを使えば S3 の権限なしでアップロードできます。ここまでは、うまくいくはずでした。

## 落とし穴 1：`log_model` が 404 になる

MLflow 3 の標準の手順どおり、`mlflow.pyfunc.log_model` でモデルを登録しようとすると、次のエラーで失敗しました。

```text
Presigned upload URL request failed (HTTP 404)
```

原因は、sagemaker-mlflow 0.5.0 が、署名付き URL を求めるときに run の ID をどう取り出しているかにありました。artifact の URI のうち、**最後に出てくる `artifacts` の直前の部分を run の ID とみなします**。

```python
# sagemaker-mlflow 0.5.0 の s3_presigned_artifact_repo.py より（抜粋）
def _extract_run_id(self) -> Optional[str]:
    """Extract run_id from artifact_uri using reverse scan for last 'artifacts' segment.

    Pattern: s3://bucket/.../<run_id>/artifacts/...
    """
```

run の artifact の URI は `.../<run_id>/artifacts/...` なので、これで正しく取り出せます。ところが、MLflow 3 の `log_model` は、モデルを LoggedModel という別の置き場（`.../models/<model_id>/artifacts/...`）に上げます。この URI からは、**モデルの ID が run の ID として取り出され**、App に送られます。そんな run は無いので、404 になります。

### 回避：run の artifact に上げて、版を作る

`log_model` を使わず、次の 3 段に分けました。

1. pyfunc のモデルを、`mlflow.pyfunc.save_model` で手元に保存する
2. 保存したディレクトリを、学習の run の artifact（`registry/<モデルの種類>`）として上げる
3. その URI を指定して、`create_model_version` で版を作る

```python
# 説明用に簡略化したコード
mlflow.pyfunc.save_model(
    str(model_dir),
    python_model=PickledModel(),
    artifacts={"model_pkl": str(model_pkl), "threshold_json": str(threshold_json)},
    pip_requirements=["joblib"],
)
mlflow.log_artifacts(str(model_dir), artifact_path="registry/base")  # run の artifact に上げる

client = MlflowClient()
mv = client.create_model_version(
    name="my-model",
    source=f"{run.info.artifact_uri}/registry/base",
    run_id=run.info.run_id,
    tags={"sha256": sha256_of(model_pkl)},
)
```

run の artifact なので、署名付き URL でのアップロードがそのまま通ります。版は学習の run に結び付くので、どの学習から生まれた版かも辿れます。

### flavor ではなく pyfunc にした理由

モデルは LightGBM 単体ではなく、説明器やキャリブレーション、カテゴリの対応表などを持つ dict です。LightGBM の flavor で登録すると、LightGBM 本体しか入らず、推論に要るものが欠けます。保存し直すので、ファイルのハッシュも変わります。

pyfunc の artifacts に pickle のファイルをそのまま入れれば、バイト列のコピーになります。Registry から取り出したファイルと、学習が作った元のファイルは、SHA-256 で一致します。版の tags にもハッシュを残し、取り出したときに照合しています。

## 落とし穴 2：取り出しが 3〜5MB を超えると 502 になる

取り出しは、最初は App の REST API の `GET /model-versions/get-artifact`（登録モデルの名前・版・パスを指定する API）を使っていました。開発環境でも検証環境でも、問題なく取り出せていました。

ところが、本番で取り出すと HTTP 502 になりました。

```text
{"message": "Internal server error"}
```

違いは、モデルの大きさでした。開発環境と検証環境のモデルは 100KB 未満で、本番のモデルは約 27MB です。開発環境で、大きさを変えたファイルを上げて試しました。

| ファイルの大きさ | 結果 |
| ---: | --- |
| 1MB | 200 |
| 3MB | 200 |
| 5MB | **502** |
| 6MB・8MB・10MB・20MB・50MB | **502** |

502 は 0.7〜3 秒で返ってきました。時間切れではなく、**応答の大きさの上限**です。一時的なものでもありませんでした。

### 回避：署名付き URL を発行する API で取り出す

App には、artifact を取り出すための S3 の署名付き URL を発行する API（`POST /api/2.0/mlflow/artifacts/presigned-download-url`）があります。この URL から取り出すと、開発環境で 50MB のファイルも 0.8 秒で取り出せ、ハッシュも一致しました。本番の約 27MB のモデルも、この方法で取り出せています。

```python
# 説明用に簡略化したコード
from mlflow.utils import rest_utils
from mlflow.utils.request_utils import cloud_storage_http_request
from sagemaker_mlflow.host_creds import get_host_creds

response = rest_utils.http_request(
    get_host_creds(tracking_uri),               # App の ARN から認証情報を作る
    "/api/2.0/mlflow/artifacts/presigned-download-url",
    "POST",
    json={"run_id": run_id, "path": "registry/base/artifacts/model.pkl"},
)
presigned_url = response.json()["presigned_url"]
got = cloud_storage_http_request("get", presigned_url, timeout=600)
dest.write_bytes(got.content)
```

URL は App が自分のサービスロールで発行するので、呼ぶ側に要るのは App を呼ぶ権限だけです。**タスクのロールに S3 の権限を足す必要はありません。**

気を付けた点が 2 つあります。

- **署名付き URL をログに出さない。** 期限内なら誰でも使える URL なので、失敗したときの例外やログに URL を含めません。この例外は、推論の失敗ログや監視の通知にそのまま流れるためです。気を付けたのは 2 つの場合です
  - **HTTP エラーの応答**：`raise_for_status` の例外の文面には URL が入るので使わず、状態コードとパスだけの例外を送出する
  - **接続の失敗やリトライの上限**：requests が送出する例外の文面にも URL が入る。`requests.RequestException` を捕まえ、例外の種類とパスだけの例外を `from None` で送出し、元の例外（URL を含む）をトレースバックにも残さない。テストで、文面にもトレースバックにも URL が出ないことを確かめている
- **取り出しを 1 か所にまとめる。** この API は、sagemaker-mlflow 0.5.0 のクライアントには実装がなく、App の API を直接呼んでいます。推論も学習の比較も評価も、取り出しは 1 つの関数を通すようにしました。App の版を上げるときは、この関数を確かめる、と設計書に書いてあります

## もう 1 つ：`download_artifacts` は S3 を直接読む

MLflow の標準の `mlflow.artifacts.download_artifacts`（`models:/...` の URI を渡すもの）は、artifact store を S3 で直接読みます。S3 の権限を付けていないタスクのロールでは、`s3:ListBucket` で拒否されました。

S3 の権限を絞る方針なら、この関数も使えません。手元の開発環境（ローカルの MLflow サーバーやテストのファイルストア）では、MLflow の標準の取り出しを使い、App のときだけ署名付き URL の経路に分けています。

## まとめ

| 落とし穴 | 原因 | 回避 |
| --- | --- | --- |
| `log_model` が 404 | 署名付き URL のアップロードが、run の artifact の URI からしか run の ID を取り出せない | 手元に保存し、run の artifact に上げて `create_model_version` で版を作る |
| `get-artifact` が 502 | 応答の大きさに 3〜5MB の上限がある | 署名付き URL を発行する API で取り出す |
| `download_artifacts` が拒否される | S3 を直接読む | 署名付き URL の経路を使う |

学びは 2 つです。

1. **小さいモデルの検証環境では、上限に当たらない。** 開発環境と検証環境のモデルが小さかったので、取り出しの上限は本番で初めて見つかりました。取り出しまで、本番と同じ大きさで確かめるべきでした
2. **権限を絞る方針は、使える API を決める。** S3 の権限を付けないと決めたので、標準の関数がいくつも使えませんでした。どの API が S3 を直接読むかを、最初に洗い出しておくと迷いません

## 参考

- [Amazon SageMaker AI: MLflow Apps](https://docs.aws.amazon.com/sagemaker/latest/dg/mlflow.html)
- [aws/sagemaker-mlflow](https://github.com/aws/sagemaker-mlflow)
- [MLflow: Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [MLflow: Custom Python Models（pyfunc）](https://mlflow.org/docs/latest/ml/traditional-ml/tutorials/creating-custom-pyfunc/)
