<div align="center">

# Zovda Python SDK

**하나의 API로 모든 데이터·AI 기능을 — 사용량 기반 과금, 즉시 사용, MCP 네이티브.**

![license](https://img.shields.io/badge/license-MIT-green)
![python](https://img.shields.io/badge/python-3.8%2B-blue)
![pip](https://img.shields.io/badge/pip-zovda-blue)

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

</div>

---

[Zovda](https://www.zovda.com)는 **데이터 / AI API 전달·과금 허브**입니다. 하나의 통합된 **REST API와
Python SDK**로 **데이터 API, AI 워크플로, 소셜 리스닝, 감정 분석, AI 에이전트**에 접근하세요. 수많은
공급자를 일일이 연동할 필요 없이 단일 게이트웨이만 호출하면 됩니다 — 표준화된 엔드포인트, 자동 생성
문서, **사용량 기반 과금(쓴 만큼만)**, 그리고 **MCP(Model Context Protocol) 네이티브 지원**으로
**Claude, Coze, Cursor, Manus** 같은 AI 에이전트가 도구를 직접 발견·호출할 수 있습니다.

Zovda Python SDK로 **마켓 인텔리전스, 브랜드·평판 모니터링, 소셜 미디어 모니터링, 경쟁사 분석,
KOL / 인플루언서 리서치, LLM / RAG·AI 에이전트용 데이터 파이프라인**을 구축하세요 — 주요 소셜
플랫폼을 대상으로 감정·정서·엔티티·브랜드 언급·번역·언어 감지 등 AI 분석을 내장하고 있습니다.

이것은 Zovda 공식 **Python SDK / API 클라이언트**입니다. 하나의 클라이언트로 모든 제품을 호출하세요.

## 설치

```bash
pip install zovda
```

> 아직 PyPI에 게시되지 않았나요? 소스에서 설치:
> `pip install git+https://github.com/zovda/zovda-python`

## API 키 발급

[Zovda 콘솔](https://hub.zovda.com)에 로그인 → **토큰 관리** → 토큰 생성.
이 토큰이 곧 `X-API-Key`입니다.

## 빠른 시작

```python
from zovda import ZovdaClient

client = ZovdaClient(api_key="YOUR_TOKEN")

# 동기 데이터 호출: GET /v1/<product_code>?keyword=example
data = client.get("your_product", params={"keyword": "example"})
print(data)
```

## 사용법

### raw vs parsed 전달 형식

```python
# raw(기본): 업스트림 응답 원문, 호출당 과금
raw = client.get("some_product", params={"q": "your keyword"})

# parsed: 레코드 행으로 정리, 레코드당 과금
rows = client.parsed("some_product", params={"q": "your keyword"})
```

### JSON 본문으로 POST

```python
res = client.post("some_product", json={"keyword": "your keyword", "limit": 50})
```

### 비동기 데이터 작업

```python
resp = client.post("some_async_product", json={"keyword": "your keyword"})
task_id = resp.get("task_id") or resp.get("id")

result = client.wait_task(task_id, interval=2, timeout=300)   # 완료될 때까지 폴링
print(result["status"], result)
```

### 워크플로

```python
run = client.run_workflow("your_workflow", json={"Keywords": ["keyword1", "keyword2"]})
# 비동기 워크플로 -> 폴링, 동기 워크플로 -> 출력 직접 반환
if run.get("run_id"):
    final = client.wait_workflow(run["run_id"], timeout=900)
    print(final["output"])
```

### 스킬 & 에이전트

```python
answer = client.run_skill("your_agent", question="오늘의 브랜드 평판을 요약해 줘")
print(answer)
```

### 오류 처리

```python
from zovda import ZovdaError, AuthError, InsufficientBalanceError

try:
    client.get("some_product")
except AuthError:
    ...                      # 401 — 잘못된 API 키
except InsufficientBalanceError:
    ...                      # 402 — 잔액 부족, 충전 필요
except ZovdaError as e:
    print(e.status, e.message, e.trace_id)   # 지원 문의용으로 trace_id 보관
```

## 설정

```python
client = ZovdaClient(
    api_key="YOUR_TOKEN",
    base_url="https://gateway.zovda.com/v1",  # 기본값
    timeout=60,
)
```

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `api_key` | – | 토큰. `X-API-Key`로 전송. |
| `base_url` | `https://gateway.zovda.com/v1` | 게이트웨이 기본 URL. |
| `timeout` | `60` | 요청별 타임아웃(초). |

## MCP

Zovda는 **MCP 네이티브**입니다 — AI 에이전트(Claude, Coze, Cursor, Manus 등)가 구독한 도구를 직접
발견하고 호출할 수 있습니다. MCP 설정은 [zovda.com](https://www.zovda.com) 참조.

## 제품 카탈로그

사용 가능한 제품(데이터 API, AI 워크플로, 스킬, 에이전트)의 완전하고 최신인 목록은
[Zovda 콘솔](https://hub.zovda.com)에 있습니다. 로그인하여 카탈로그를 둘러보고 각 제품의 계약(파라미터·
응답 스키마)을 확인한 뒤 구독하세요. 자세한 내용은 [www.zovda.com](https://www.zovda.com) 참조.

## 활용 사례

- **소셜 리스닝 / 소셜 미디어 모니터링** — 주요 플랫폼 전반에서 키워드·채널·해시태그 수집
- **브랜드·평판 모니터링** — AI 기반 감정·정서·브랜드 언급 분석
- **마켓 & 경쟁사 인텔리전스** — 트렌드 감지, 글로벌 브랜드·크로스보더 이커머스용 제품/경쟁사 인사이트
- **KOL / 인플루언서 리서치** — 크리에이터 발굴 및 engagement 분석
- **AI 에이전트용 데이터 API** — MCP를 통해 정제된 구조화 데이터를 LLM / RAG / 에이전트에 공급
- **자동 데이터 파이프라인** — 수집·AI 분석·저장·검색·리포트의 다단계 오케스트레이션

## 컴플라이언스 및 면책

Zovda는 공급자 통합을 통해 데이터를 집계합니다. 취득한 데이터의 사용이 관련 법령(**GDPR, PDPA,
PIPL** 등 데이터 보호 법규 포함)과 제3자 플랫폼의 이용약관을 준수하도록 보장할 책임은 사용자에게
있습니다. 사용 권한이 있는 데이터만 처리하고, 개인정보·프라이버시 요건을 존중하며, 적법한 근거가
있는 경우에만 민감한 개인정보를 저장하세요.

Zovda와 본 SDK는 어떠한 제3자 플랫폼과도 **제휴·보증·후원 관계가 없습니다**. 모든 제품명, 로고,
상표는 각 소유자의 자산이며 설명 목적으로만 참조됩니다.

## 키워드

`data api` · `ai api` · `python sdk` · `api client` · `mcp` · `model context protocol` ·
`소셜 리스닝` · `소셜 미디어 모니터링` · `감정 분석` · `브랜드 모니터링` · `마켓 인텔리전스` ·
`경쟁사 분석` · `KOL` · `인플루언서 마케팅` · `LLM` · `RAG` · `AI 에이전트` · `데이터 파이프라인` ·
`사용량 기반 과금`

## 라이선스

[MIT](LICENSE) © Zovda PTE. LTD. · [www.zovda.com](https://www.zovda.com) · lucas@zovda.com
