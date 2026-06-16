<div align="center">

# Zovda Python SDK

**ひとつの API で、あらゆるデータと AI 機能へ — 従量課金・すぐ使える・MCP ネイティブ。**

![license](https://img.shields.io/badge/license-MIT-green)
![python](https://img.shields.io/badge/python-3.8%2B-blue)
![pip](https://img.shields.io/badge/pip-zovda-blue)

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

</div>

---

[Zovda](https://www.zovda.com) は **データ / AI API のデリバリー＆課金ハブ**です。ひとつの統一された
**REST API と Python SDK** で、**データ API、AI ワークフロー、ソーシャルリスニング、感情分析、AI
エージェント**にアクセスできます。多数のベンダーを個別に統合する代わりに、単一のゲートウェイを呼び出す
だけ — 標準化されたエンドポイント、自動生成ドキュメント、**従量課金(使った分だけ)**、そして
**MCP(Model Context Protocol)ネイティブ対応**で、**Claude・Coze・Cursor・Manus** などの AI
エージェントがツールを直接発見・呼び出しできます。

Zovda Python SDK を使えば、**マーケットインテリジェンス、ブランド・評判モニタリング、ソーシャル
メディア監視、競合分析、KOL / インフルエンサー調査、LLM / RAG・AI エージェント向けのデータパイプ
ライン**を構築できます — 主要なソーシャルプラットフォームを対象に、感情・エモーション・エンティティ・
ブランド言及・翻訳・言語判定などの AI 分析を内蔵。

これは Zovda 公式 **Python SDK / API クライアント**です。ひとつのクライアントで、すべてのプロダクトを。

## インストール

```bash
pip install zovda
```

> まだ PyPI に未公開ですか？ソースからインストール:
> `pip install git+https://github.com/zovda/zovda-python`

## API キーの取得

[Zovda コンソール](https://hub.zovda.com) にログイン → **トークン管理** → トークンを作成。
そのトークンが `X-API-Key` です。

## クイックスタート

```python
from zovda import ZovdaClient

client = ZovdaClient(api_key="YOUR_TOKEN")

# 同期データ呼び出し：GET /v1/<product_code>?keyword=example
data = client.get("your_product", params={"keyword": "example"})
print(data)
```

## 使い方

### raw と parsed の配信形式

```python
# raw（デフォルト）：上流レスポンスそのまま、呼び出し単位の課金
raw = client.get("some_product", params={"q": "your keyword"})

# parsed：レコード行に整形、レコード単位の課金
rows = client.parsed("some_product", params={"q": "your keyword"})
```

### JSON ボディで POST

```python
res = client.post("some_product", json={"keyword": "your keyword", "limit": 50})
```

### 非同期データタスク

```python
resp = client.post("some_async_product", json={"keyword": "your keyword"})
task_id = resp.get("task_id") or resp.get("id")

result = client.wait_task(task_id, interval=2, timeout=300)   # 完了までポーリング
print(result["status"], result)
```

### ワークフロー

```python
run = client.run_workflow("your_workflow", json={"Keywords": ["keyword1", "keyword2"]})
# 非同期ワークフロー -> ポーリング、同期ワークフロー -> 出力を直接返す
if run.get("run_id"):
    final = client.wait_workflow(run["run_id"], timeout=900)
    print(final["output"])
```

### スキルとエージェント

```python
answer = client.run_skill("your_agent", question="今日のブランド評判を要約して")
print(answer)
```

### エラーハンドリング

```python
from zovda import ZovdaError, AuthError, InsufficientBalanceError

try:
    client.get("some_product")
except AuthError:
    ...                      # 401 — API キーが無効
except InsufficientBalanceError:
    ...                      # 402 — 残高不足、チャージしてください
except ZovdaError as e:
    print(e.status, e.message, e.trace_id)   # サポート用に trace_id を保持
```

## 設定

```python
client = ZovdaClient(
    api_key="YOUR_TOKEN",
    base_url="https://gateway.zovda.com/v1",  # デフォルト
    timeout=60,
)
```

| オプション | デフォルト | 説明 |
| --- | --- | --- |
| `api_key` | – | トークン。`X-API-Key` として送信。 |
| `base_url` | `https://gateway.zovda.com/v1` | ゲートウェイのベース URL。 |
| `timeout` | `60` | リクエストごとのタイムアウト（秒）。 |

## MCP

Zovda は **MCP ネイティブ**です — AI エージェント（Claude、Coze、Cursor、Manus など）が、購読済みの
ツールを直接発見・呼び出しできます。MCP の設定は [zovda.com](https://www.zovda.com) を参照。

## プロダクトカタログ

利用可能なプロダクト（データ API、AI ワークフロー、スキル、エージェント）の完全かつ最新の一覧は
[Zovda コンソール](https://hub.zovda.com) にあります。ログインしてカタログを閲覧し、各プロダクトの
コントラクト（パラメータとレスポンススキーマ）を確認して購読できます。詳しくは
[www.zovda.com](https://www.zovda.com) を参照。

## ユースケース

- **ソーシャルリスニング / ソーシャルメディア監視** — 主要プラットフォーム横断でキーワード・チャンネル・ハッシュタグを収集
- **ブランド・評判モニタリング** — AI による感情・エモーション・ブランド言及分析
- **マーケット＆競合インテリジェンス** — トレンド検出、グローバルブランド・越境 EC 向けの商品/競合インサイト
- **KOL / インフルエンサー調査** — クリエイター発見とエンゲージメント分析
- **AI エージェント向けデータ API** — MCP 経由でクリーンな構造化データを LLM / RAG / エージェントへ
- **自動データパイプライン** — 収集・AI 分析・保存・検索・レポートの多段オーケストレーション

## コンプライアンスと免責

Zovda はプロバイダー統合を通じてデータを集約します。取得したデータの利用が、適用される法令
(**GDPR・PDPA・PIPL** などのデータ保護法を含む)および第三者プラットフォームの利用規約に準拠する
ことは、利用者の責任です。利用権のあるデータのみを処理し、プライバシーと個人データの要件を尊重し、
法的根拠がある場合にのみ機微な個人情報を保存してください。

Zovda および本 SDK は、いかなる第三者プラットフォームとも**提携・推奨・スポンサー関係にありません**。
すべての製品名・ロゴ・商標は各権利者に帰属し、説明目的でのみ参照しています。

## キーワード

`data api` · `ai api` · `python sdk` · `api client` · `mcp` · `model context protocol` ·
`ソーシャルリスニング` · `ソーシャルメディア監視` · `感情分析` · `ブランドモニタリング` ·
`マーケットインテリジェンス` · `競合分析` · `KOL` · `インフルエンサー` · `LLM` · `RAG` ·
`AI エージェント` · `データパイプライン` · `従量課金`

## ライセンス

[MIT](LICENSE) © Zovda PTE. LTD. · [www.zovda.com](https://www.zovda.com) · lucas@zovda.com
