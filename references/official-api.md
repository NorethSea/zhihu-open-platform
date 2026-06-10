# Zhihu Open Platform Official API Reference

This reference condenses the official docs fetched from:

```text
https://developer.zhihu.com/docs?key=authorization
https://developer.zhihu.com/console/api/v2/docs
```

Snapshot used while creating this skill: 2026-06-08.

## Documentation Keys

The official docs JSON currently contains these relevant entries:

| Category | Key | Tab |
| --- | --- | --- |
| guide | `authorization` | 鉴权 |
| api | `global_search` | 全网搜索 API |
| api | `zhihu_search` | 知乎搜索 API |
| api | `hot_list` | 知乎热榜 API |
| api | `zhida` | 直答 API |
| skill | `zhida_skill` | 直答 Skill |
| skill | `zhihu_search_skill` | 知乎搜索 Skill |
| skill | `global_search_skill` | 全网搜索 Skill |
| skill | `hot_list_skill` | 知乎热榜 Skill |
| mcp | `global_search_mcp` | 全网搜索 MCP |
| mcp | `hot_list_mcp` | 知乎热榜 MCP |
| mcp | `zhihu_search_mcp` | 知乎搜索 MCP |
| mcp | `zhida_mcp` | 直答 MCP |

## Authentication

Recommended auth:

```text
Authorization: Bearer <your_access_secret>
X-Request-Timestamp: <unix_seconds>
Content-Type: application/json
```

Notes:

- Access Secret is available in the Zhihu Open Platform profile page: `https://developer.zhihu.com/profile`.
- The server validates both `Authorization` and `X-Request-Timestamp`.
- `X-Request-Timestamp` must be a second-level Unix timestamp.
- Credential lookup should prefer `ZHIHU_ACCESS_SECRET` in the process environment, then `<skill-dir>/.env`, then explicit user input.
- If using the skill-local `.env`, keep the file private and use `chmod 600`. Format: `ZHIHU_ACCESS_SECRET=...`.

## REST API

### `zhihu_search`

Purpose: Zhihu in-site content search. Returns relevant questions, answers, or articles.

```text
GET https://developer.zhihu.com/api/v1/content/zhihu_search
```

Query:

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Query` | String | Yes | Must not be empty |
| `Count` | Int32 | No | Default 10, max 10; `<=0` falls back to 10, `>10` is truncated to 10 |

Response `Data`:

| Field | Type | Notes |
| --- | --- | --- |
| `HasMore` | Bool | Current implementation fixed to `false` |
| `SearchHashId` | String | Search request identifier |
| `Items` | Array[Item] | Search result list |
| `EmptyReason` | String | Optional empty-result reason |

Item fields:

```text
Title, ContentType, ContentID, ContentText, Url,
CommentCount, VoteUpCount, AuthorName, AuthorAvatar,
AuthorBadge, AuthorBadgeText, EditTime,
CommentInfoList, AuthorityLevel, RankingScore
```

Known error codes:

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `10001` | Parameter error |
| `20001` | Auth failure |
| `30001` | Frequency limit |
| `90001` | Internal error |

### `hot_list`

Purpose: Current Zhihu hot list. Returns structured title, link, thumbnail, and summary.

```text
GET https://developer.zhihu.com/api/v1/content/hot_list
```

Query:

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Limit` | Int32 | No | Default 30, max 30; invalid values fall back to 30 |

Response `Data`:

| Field | Type | Notes |
| --- | --- | --- |
| `Total` | Int64 | Actual returned count |
| `Items` | Array[Item] | Hot list items |

Item fields:

```text
Title, Url, ThumbnailUrl, Summary
```

Notes:

- Current docs say it returns only questions and articles.
- `ThumbnailUrl` and `Summary` always exist; unavailable values are empty strings.

### `global_search`

Purpose: Full web content search.

```text
GET https://developer.zhihu.com/api/v1/content/global_search
```

Query:

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Query` | String | Yes | Search keywords |
| `Count` | Int32 | No | Default 10, max 20 |
| `Filter` | String | No | Advanced filter expression; URL encode it |
| `SearchDB` | String | No | `all`, `realtime`, `static`; default `all` |

Filter syntax:

- Supported fields: `host` and `publish_time`.
- `host` supports `==` and `!=`; string values must use double quotes.
- `publish_time` supports `==`, `!=`, `>`, `>=`, `<`, `<=`; numeric values are second-level timestamps without quotes.
- `AND` and `OR` must be uppercase. `AND` has higher precedence than `OR`.
- Parentheses are supported.
- `host=="zhihu.com"` and subdomain filters are not supported. Use `zhihu_search` for Zhihu-only search.

Examples:

```text
host=="example.com"
host=="example.com" AND publish_time>=1778494631
(host=="example.com" OR host=="news.example.com") AND publish_time>1778494631
```

Response item fields largely match `zhihu_search`:

```text
Title, ContentType, ContentID, ContentText, Url,
CommentCount, VoteUpCount, AuthorName, AuthorAvatar,
AuthorBadge, AuthorBadgeText, EditTime,
CommentInfoList, AuthorityLevel
```

### `zhida`

Purpose: Zhihu Direct Answer model endpoint.

```text
POST https://developer.zhihu.com/v1/chat/completions
```

Body:

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `model` | String | Yes | `zhida-fast-1p5`, `zhida-thinking-1p5`, `zhida-agent` |
| `messages` | Array[Message] | Yes | Chat messages |
| `stream` | Bool | No | Default `false` |

Message:

| Name | Type | Required |
| --- | --- | --- |
| `role` | String | Yes |
| `content` | String | Yes |

Response:

- `stream=false`: JSON chat completion.
- `stream=true`: `text/event-stream`.
- Non-streaming choices may include `message.reasoning_content` and `message.content`.

Model notes:

| Model | Meaning |
| --- | --- |
| `zhida-fast-1p5` | Fast daily answer |
| `zhida-thinking-1p5` | Deeper reasoning model |
| `zhida-agent` | Intelligent retrieval and answer |

## Official MCP

### Common MCP over SSE Pattern

For `global_search`, `hot_list`, and `zhihu_search`:

1. Connect to the `SSE URL` with `Authorization: Bearer <secret>` and `Accept: text/event-stream`.
2. Read the `endpoint` event. It returns a message path with `sessionId`.
3. Send `initialize`, `tools/list`, and `tools/call` JSON-RPC requests to that message URL.
4. Tool results are returned asynchronously through the existing SSE channel, not directly in the POST body.

Use an existing MCP client when possible.

### MCP Endpoints

| Tool | SSE URL | Message URL |
| --- | --- | --- |
| `global_search` | `https://developer.zhihu.com/api/mcp/global_search/v1/sse` | `https://developer.zhihu.com/api/mcp/global_search/v1/message` |
| `hot_list` | `https://developer.zhihu.com/api/mcp/hot_list/v1/sse` | `https://developer.zhihu.com/api/mcp/hot_list/v1/message` |
| `zhihu_search` | `https://developer.zhihu.com/api/mcp/zhihu_search/v1/sse` | `https://developer.zhihu.com/api/mcp/zhihu_search/v1/message` |

MCP tool args:

| Tool | Args |
| --- | --- |
| `zhihu_search` | `query` required, length 2-100; `count` optional, 1-10, default 10 |
| `hot_list` | `limit` optional, 1-30, default 30 |
| `global_search` | `query` required, length 2-100; `count` optional, 1-20; `filter` optional; `search_db` optional: `all`, `realtime`, `static` |

MCP result format:

- The official docs describe tool results as MCP `text` content.
- Returned text is structured XML-like content intended for model consumption.
- Preserve the full text unless the user specifically asks for extraction or summarization.

### `zhida` MCP

Transport: MCP Streamable HTTP.

```text
POST https://developer.zhihu.com/api/mcp/zhida/v1/stream
```

Tool: `zhida`

Args:

| Name | Required | Notes |
| --- | --- | --- |
| `query` | Yes | User question |
| `member_id` | No | Reserved, can omit |
| `model` | Yes | Recommended daily model: `zhida-fast-1p5` |

Supported models:

```text
zhida-fast-1p5
zhida-thinking-1p5
zhida-agent
```

Notes:

- A single `stream` endpoint carries `initialize`, `tools/list`, and `tools/call`.
- `tools/call` waits for a complete downstream Direct Answer result by default.
- If incremental events or richer reasoning process are required, use the native `zhida` REST endpoint instead of the MCP tool.

## Implementation Guidance

- Store the secret as `ZHIHU_ACCESS_SECRET` or in a secure secret manager. Avoid writing it into project files.
- Always send a fresh timestamp.
- Use `--data-urlencode` for query and filter values in shell commands.
- Include request parameters in debugging output, but redact the token.
- If building a wrapper, return normalized fields plus the raw response when useful.
- If reporting factual research, cite the returned `Url` fields and distinguish summaries from full content.
