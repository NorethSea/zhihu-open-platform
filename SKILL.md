---
name: zhihu-open-platform
description: 适用于知乎（zhihu）站内搜索、知乎热榜、全网搜索、知乎直答、developer.zhihu.com 官方文档接入。
---

# Zhihu Open Platform

通过知乎开放平台官方 API 访问知乎内容，不依赖浏览器 cookie、逆向签名或爬虫。

## When to Use

- 搜索知乎内容、查看热榜、使用知乎直答。
- 涉及 `developer.zhihu.com`、`Access Secret`、`Bearer`、`zhihu_search`、`global_search`、`hot_list`、`zhida` 或知乎 MCP。
- 为其他 skill、MCP 或自动化接入知乎官方能力。

## When NOT to Use

- 非官方的知乎爬虫、cookie 复用、`zse96` 或逆向 API——那是另一条风险更高的路径。
- 只需要通用网页搜索、不关心知乎官方数据。
- 发布、评论、投票、操作个人知乎账号——官方文档目前覆盖搜索、热榜和直答，不含账号操作。

## Source of Truth

官方文档：`https://developer.zhihu.com/docs?key=authorization`（SPA 页面，若无法抓取则直接取 JSON：`curl -L 'https://developer.zhihu.com/console/api/v2/docs'`）。

API 概览见 `references/official-api.md`，各端点详情见对应 reference（`zhihu-search.md`、`hot-list.md`、`global-search.md`、`zhida.md`），MCP 见 `references/mcp.md`。

## Quick Start

脚本位于 `scripts/`，Python stdlib-only，无外部依赖。设置 `ZHIHU_ACCESS_SECRET` 后直接调用：

```bash
# 知乎搜索
python3 scripts/zhihu-search.py '{"query":"RAG 评测","count":5}'

# 热榜
python3 scripts/hot-list.py '{"limit":10}'

# 全网搜索
python3 scripts/global-search.py '{"query":"人工智能","count":5,"search_db":"all"}'

# 直答
python3 scripts/zhida.py '{"model":"zhida-fast-1p5","messages":[{"role":"user","content":"如何理解 rave 文化"}]}'
```

所有脚本输出归一化的 JSON，错误以 `{"error":"...","exit_code":1}` 格式输出。脚本启动时自动加载 `<skill-dir>/.env`，无需手动 `export`。

**优先使用脚本而非 raw curl**——脚本自动处理鉴权、参数校验、超时和输出归一化，比直接调 API 更可靠。需要 raw curl 时参考各端点 reference。

## Core Decision

| 需求 | 方式 | 说明 |
| --- | --- | --- |
| 知乎站内搜索 | `scripts/zhihu-search.py` | 搜问题、回答、文章 → `references/zhihu-search.md` |
| 知乎热榜 | `scripts/hot-list.py` | 当前热门话题 → `references/hot-list.md` |
| 全网搜索 | `scripts/global-search.py` | 通用网页搜索 → `references/global-search.md` |
| 直答生成 | `scripts/zhida.py` | 知乎直答模型 → `references/zhida.md` |
| MCP 接入 | 官方 MCP 端点 | → `references/mcp.md` |

## Auth

所有接口都需要知乎开放平台的 Access Secret（从 `https://developer.zhihu.com/profile` 获取）：

```text
Authorization: Bearer <your_...ret>
X-Request-Timestamp: <unix_seconds>
Content-Type: application/json
```

### 必需环境变量

| 变量 | 说明 |
| --- | --- |
| `ZHIHU_ACCESS_SECRET` | Bearer auth token |

### 可选环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `ZHIHU_OPENAPI_BASE_URL` | `https://developer.zhihu.com` | 所有端点的基础 URL |
| `ZHIHU_ZHIHU_SEARCH_URL` | — | 覆盖 zhihu_search 端点 |
| `ZHIHU_HOT_LIST_URL` | — | 覆盖 hot_list 端点 |
| `ZHIHU_GLOBAL_SEARCH_URL` | — | 覆盖 global_search 端点 |
| `ZHIHU_ZHIDA_URL` | — | 覆盖 zhida 端点 |

单端点 URL 覆盖优先于 `ZHIHU_OPENAPI_BASE_URL`。

### Credential 查找顺序

1. 当前进程环境变量 `ZHIHU_ACCESS_SECRET`
2. Skill 本地 `.env`：`<skill-dir>/.env`（格式：`ZHIHU_ACCESS_SECRET=***`，`chmod 600`，不入 git）
3. 以上都没有时询问主人

**绝不**打印、记录、提交或在工作区存放 Access Secret。

## Result Handling

- 保留源 URL、内容类型、作者、编辑时间、投票/评论数等字段。
- `ContentText` 是摘要/节选，不一定是全文。
- 热榜结果标注请求日期（热点时效性强）。
- 直答结果区分「模型生成的回答」和「检索到的知乎证据」。

## Failure Modes

| Code | 含义 | 处理 |
| --- | --- | --- |
| 缺 secret | 未配置凭证 | 引导去 `https://developer.zhihu.com/profile` 获取 |
| `20001` | 鉴权失败 | 检查 Bearer token 和时间戳 |
| `30001` | 频率限制 | 减少请求或等待 |
| 文档页不可读 | 无法抓取 SPA | fetch `/console/api/v2/docs` |

各端点详情见对应 reference：`references/zhihu-search.md`、`references/hot-list.md`、`references/global-search.md`、`references/zhida.md`，概览见 `references/official-api.md`。
