<div align="center">

# Zovda Python SDK

**One API for data & AI capabilities — usage-based, ready to use, MCP-native.**

![license](https://img.shields.io/badge/license-MIT-green)
![python](https://img.shields.io/badge/python-3.8%2B-blue)
![pip](https://img.shields.io/badge/pip-zovda-blue)

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

</div>

---

[Zovda](https://www.zovda.com) is a **Data / AI API delivery & billing hub** — one unified **REST API and
Python SDK** for **data APIs, AI workflows, social listening, sentiment analysis and AI agents**. Instead of
integrating dozens of vendors one by one, you call a single gateway with standardized endpoints, auto-generated
documentation, **usage-based (pay-as-you-go) billing**, and **native MCP (Model Context Protocol) support** —
so AI agents such as **Claude, Coze, Cursor and Manus** can discover and call your tools directly.

Use the Zovda Python SDK to build **market intelligence, brand & reputation monitoring, social media
monitoring, competitor analysis, KOL / influencer research, and data pipelines for LLM / RAG and AI-agent
applications** — across major social platforms, with built-in AI analysis for sentiment, emotion, entities,
brand mentions, translation and language detection.

This is the official **Python SDK / API client** for Zovda. One client, every product.

## Install

```bash
pip install zovda
```

> Not published to PyPI yet? Install from source:
> `pip install git+https://github.com/zovda/zovda-python`

## Get an API key

Log in to the [Zovda console](https://hub.zovda.com) → **Token management** → create a token.
That token is your `X-API-Key`.

## Quickstart

```python
from zovda import ZovdaClient

client = ZovdaClient(api_key="YOUR_TOKEN")

# Synchronous data call: GET /v1/<product_code>?keyword=example
data = client.get("your_product", params={"keyword": "example"})
print(data)
```

## Usage

### Raw vs. parsed delivery

```python
# raw (default): the upstream response, billed per call
raw = client.get("some_product", params={"q": "your keyword"})

# parsed: cleaned record rows, billed per record
rows = client.parsed("some_product", params={"q": "your keyword"})
```

### POST with a JSON body

```python
res = client.post("some_product", json={"keyword": "your keyword", "limit": 50})
```

### Async data tasks

```python
resp = client.post("some_async_product", json={"keyword": "your keyword"})
task_id = resp.get("task_id") or resp.get("id")

result = client.wait_task(task_id, interval=2, timeout=300)   # polls until done
print(result["status"], result)
```

### Workflows

```python
run = client.run_workflow("your_workflow", json={"Keywords": ["keyword1", "keyword2"]})
# async workflow -> poll; sync workflow -> output returned directly
if run.get("run_id"):
    final = client.wait_workflow(run["run_id"], timeout=900)
    print(final["output"])
```

### Skills & Agents

```python
answer = client.run_skill("your_agent", question="Summarize today's brand sentiment")
print(answer)
```

### Error handling

```python
from zovda import ZovdaError, AuthError, InsufficientBalanceError

try:
    client.get("some_product")
except AuthError:
    ...                      # 401 — bad API key
except InsufficientBalanceError:
    ...                      # 402 — top up your wallet
except ZovdaError as e:
    print(e.status, e.message, e.trace_id)   # keep trace_id for support
```

## Configuration

```python
client = ZovdaClient(
    api_key="YOUR_TOKEN",
    base_url="https://gateway.zovda.com/v1",  # default
    timeout=60,
)
```

| Option | Default | Description |
| --- | --- | --- |
| `api_key` | – | Your token, sent as `X-API-Key`. |
| `base_url` | `https://gateway.zovda.com/v1` | Gateway base URL. |
| `timeout` | `60` | Per-request timeout (seconds). |

## MCP

Zovda is **MCP-native** — AI agents (Claude, Coze, Cursor, Manus …) can discover and call your subscribed
tools directly via the **Model Context Protocol**. See [zovda.com](https://www.zovda.com) for MCP setup.

## Browse the catalog

The full, always-current list of available products — data APIs, AI workflows, skills and agents — lives in the
[Zovda console](https://hub.zovda.com): log in to browse the catalog, view each product's contract (params &
response schema) and subscribe. Learn more at [www.zovda.com](https://www.zovda.com).

## Use cases

- **Social listening & social media monitoring** — track keywords, channels and hashtags across major social platforms
- **Brand & reputation monitoring** — AI-powered sentiment, emotion and brand-mention analysis
- **Market & competitor intelligence** — trend detection and product/competitor insights for global brands and cross-border e-commerce
- **KOL / influencer research** — discover creators and analyze engagement
- **Data APIs for AI agents** — feed clean, structured data into LLM / RAG / agent workflows over MCP
- **Automated data pipelines** — orchestrate multi-step collection, AI analysis, storage, search and reporting

## Compliance & responsible use

Zovda aggregates data through provider integrations. You are responsible for ensuring your use of any
retrieved data complies with applicable laws and regulations — including data-protection laws such as
**GDPR, PDPA and PIPL** — and with the terms of service of any third-party platform. Process only data you
are authorized to use, respect privacy and personal-data requirements, and store sensitive personal
information only where you have a lawful basis.

Zovda and this SDK are **not affiliated with, endorsed by, or sponsored by** any third-party platform.
All product names, logos and trademarks are the property of their respective owners and are referenced for
descriptive purposes only.

## Keywords

`data api` · `ai api` · `python sdk` · `api client` · `rest api` · `mcp` · `model context protocol` ·
`social listening` · `social media monitoring` · `sentiment analysis` · `brand monitoring` ·
`market intelligence` · `competitor analysis` · `kol` · `influencer marketing` · `llm` · `rag` ·
`ai agents` · `data pipeline` · `pay-as-you-go api`

## License

[MIT](LICENSE) © Zovda PTE. LTD. · [www.zovda.com](https://www.zovda.com) · lucas@zovda.com
