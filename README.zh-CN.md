<div align="center">

# Zovda Python SDK

**一个 API,接入所有数据与 AI 能力——按量计费、即接即用、MCP 原生。**

![license](https://img.shields.io/badge/license-MIT-green)
![python](https://img.shields.io/badge/python-3.8%2B-blue)
![pip](https://img.shields.io/badge/pip-zovda-blue)

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

</div>

---

[Zovda](https://www.zovda.com) 是一个**数据 / AI API 交付与计费中台**——用一套统一的 **REST API 与
Python SDK**,接入**数据 API、AI 工作流、舆情监听、情感分析与 AI Agent**。无需逐个对接众多供应商,
只调用一个网关:标准化接口、自动生成文档、**按量计费(用多少付多少)**,并**原生支持 MCP(模型上下文
协议)**——让 **Claude、Coze、Cursor、Manus** 等 AI 智能体直接发现并调用你的工具。

用 Zovda Python SDK 可以构建**市场情报、品牌与口碑监测、社媒监听、竞品分析、KOL/达人研究,以及面向
LLM / RAG 与 AI Agent 的数据管道**——覆盖主流社交平台,内置情感、情绪、实体、品牌提及、翻译与语种
识别等 AI 分析。

这是 Zovda 官方 **Python SDK / API 客户端**。一个客户端,调用所有产品。

## 安装

```bash
pip install zovda
```

> 还没发布到 PyPI?从源码安装:
> `pip install git+https://github.com/zovda/zovda-python`

## 获取 API Key

登录 [Zovda 控制台](https://hub.zovda.com) → **Token 管理** → 新建 Token。
这个 Token 就是你的 `X-API-Key`。

## 快速开始

```python
from zovda import ZovdaClient

client = ZovdaClient(api_key="YOUR_TOKEN")

# 同步数据调用：GET /v1/<product_code>?keyword=example
data = client.get("your_product", params={"keyword": "example"})
print(data)
```

## 用法

### 原始(raw) vs 解析(parsed)

```python
# raw(默认)：上游响应原文，按次计费
raw = client.get("some_product", params={"q": "your keyword"})

# parsed：解析成记录行，按条计费
rows = client.parsed("some_product", params={"q": "your keyword"})
```

### POST(JSON 请求体)

```python
res = client.post("some_product", json={"keyword": "your keyword", "limit": 50})
```

### 异步数据任务

```python
resp = client.post("some_async_product", json={"keyword": "your keyword"})
task_id = resp.get("task_id") or resp.get("id")

result = client.wait_task(task_id, interval=2, timeout=300)   # 轮询至完成
print(result["status"], result)
```

### 工作流

```python
run = client.run_workflow("your_workflow", json={"Keywords": ["keyword1", "keyword2"]})
# 异步工作流 -> 轮询；同步工作流 -> 直接返回结果
if run.get("run_id"):
    final = client.wait_workflow(run["run_id"], timeout=900)
    print(final["output"])
```

### Skill 与 Agent

```python
answer = client.run_skill("your_agent", question="总结今天的品牌口碑")
print(answer)
```

### 错误处理

```python
from zovda import ZovdaError, AuthError, InsufficientBalanceError

try:
    client.get("some_product")
except AuthError:
    ...                      # 401 —— API Key 无效
except InsufficientBalanceError:
    ...                      # 402 —— 余额不足，请充值
except ZovdaError as e:
    print(e.status, e.message, e.trace_id)   # 保留 trace_id 便于排查
```

## 配置

```python
client = ZovdaClient(
    api_key="YOUR_TOKEN",
    base_url="https://gateway.zovda.com/v1",  # 默认
    timeout=60,
)
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `api_key` | – | 你的 Token，作为 `X-API-Key` 发送。 |
| `base_url` | `https://gateway.zovda.com/v1` | 网关地址。 |
| `timeout` | `60` | 单请求超时(秒)。 |

## MCP

Zovda **原生支持 MCP**——AI 智能体(Claude、Coze、Cursor、Manus 等)可直接发现并调用你已订阅的工具。
MCP 接入方式见 [zovda.com](https://www.zovda.com)。

## 产品目录

完整、实时的产品列表——数据 API、AI 工作流、Skill 与 Agent——都在 [Zovda 控制台](https://hub.zovda.com):
登录即可浏览目录、查看每个产品的接口契约(入参与响应字段)并订阅。更多信息见 [www.zovda.com](https://www.zovda.com)。

## 应用场景

- **舆情监听 / 社媒监控** —— 跨主流社交平台按关键词、频道、话题采集
- **品牌与口碑监测** —— AI 情感、情绪与品牌提及分析
- **市场与竞品情报** —— 趋势发现、选品与竞品洞察,面向出海品牌与跨境电商
- **KOL / 达人研究** —— 发现创作者并分析互动
- **面向 AI Agent 的数据 API** —— 通过 MCP 把干净的结构化数据喂给 LLM / RAG / Agent
- **自动化数据管道** —— 编排多步采集、AI 分析、存储、检索与报告

## 合规与免责

Zovda 通过供应商集成聚合数据。你需自行确保对所获取数据的使用符合适用法律法规(包括 **GDPR、PDPA、
PIPL** 等数据保护法规)以及第三方平台的服务条款;仅处理你有权使用的数据,尊重隐私与个人信息要求,
在具备合法依据时方可存储敏感个人信息。

Zovda 及本 SDK **与任何第三方平台无任何隶属、背书或赞助关系**。所有产品名称、标识与商标归各自所有者
所有,此处仅作描述性引用。

## 关键词

`数据API` · `AI API` · `Python SDK` · `API 客户端` · `MCP` · `模型上下文协议` · `舆情监听` ·
`社媒监控` · `情感分析` · `品牌监测` · `市场情报` · `竞品分析` · `KOL` · `达人营销` · `LLM` ·
`RAG` · `AI Agent` · `数据管道` · `按量计费`

## 许可证

[MIT](LICENSE) © Zovda PTE. LTD. · [www.zovda.com](https://www.zovda.com) · lucas@zovda.com
