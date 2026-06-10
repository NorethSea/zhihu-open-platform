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

完整的参数表、响应字段、错误码、curl 示例和 MCP 接入细节见 `references/official-api.md`。

## Core Decision

| 需求 | 端点 | 说明 |
| --- | --- | --- |
| 知乎站内搜索 | `zhihu_search` | 搜问题、回答、文章 |
| 知乎热榜 | `hot_list` | 当前热门话题 |
| 全网搜索 | `global_search` | 通用网页搜索；**不要**用 `host=="zhihu.com"` 过滤——官方明确应使用 `zhihu_search` |
| 直答生成 | `zhida` | 知乎直答模型回答 |
| MCP 接入 | 官方 MCP 端点 | 参考 `references/official-api.md` |
| Shell/脚本调用 | REST 端点 | 参考 `references/official-api.md` |

## Auth

所有接口都需要知乎开放平台的 Access Secret（从 `https://developer.zhihu.com/profile` 获取）：

```text
Authorization: Bearer <your_access_secret>
X-Request-Timestamp: <unix_seconds>
Content-Type: application/json
```

Credential 查找顺序：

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

完整参数、响应字段、错误码和 curl 示例见 `references/official-api.md`。
