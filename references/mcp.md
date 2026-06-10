# Zhihu Open Platform MCP Reference

MCP (Model Context Protocol) endpoints provided by Zhihu Open Platform.

## MCP Endpoints

### SSE Transport (search, hot_list, global_search)

| Tool | SSE URL | Message URL |
| --- | --- | --- |
| `global_search` | `https://developer.zhihu.com/api/mcp/global_search/v1/sse` | `https://developer.zhihu.com/api/mcp/global_search/v1/message` |
| `hot_list` | `https://developer.zhihu.com/api/mcp/hot_list/v1/sse` | `https://developer.zhihu.com/api/mcp/hot_list/v1/message` |
| `zhihu_search` | `https://developer.zhihu.com/api/mcp/zhihu_search/v1/sse` | `https://developer.zhihu.com/api/mcp/zhihu_search/v1/message` |

#### Common SSE Pattern

1. Connect to the SSE URL with `Authorization: Bearer <secret>` and `Accept: text/event-stream`
2. Read the `endpoint` event — returns a message path with `sessionId`
3. Send `initialize`, `tools/list`, and `tools/call` JSON-RPC requests to the message URL
4. Tool results arrive asynchronously through the SSE channel (not in the POST body)

Prefer an existing MCP client over manual implementation.

#### Tool Args

| Tool | Args |
| --- | --- |
| `zhihu_search` | `query` required (2-100 chars); `count` optional (1-10, default 10) |
| `hot_list` | `limit` optional (1-30, default 30) |
| `global_search` | `query` required (2-100 chars); `count` optional (1-20); `filter` optional; `search_db` optional (`all`, `realtime`, `static`) |

#### Result Format

- Tool results are MCP `text` content in structured XML-like format
- Preserve the full text unless extraction or summarization is requested

### Streamable HTTP Transport (zhida)

```
POST https://developer.zhihu.com/api/mcp/zhida/v1/stream
```

Tool: `zhida`

| Arg | Required | Notes |
| --- | --- | --- |
| `query` | Yes | User question |
| `member_id` | No | Reserved, can omit |
| `model` | Yes | `zhida-fast-1p5` (recommended), `zhida-thinking-1p5`, `zhida-agent` |

Notes:

- Single `stream` endpoint carries `initialize`, `tools/list`, and `tools/call`
- `tools/call` waits for complete Direct Answer result by default
- For incremental events or richer reasoning, use the native `zhida` REST endpoint instead
