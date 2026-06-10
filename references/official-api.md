# Zhihu Open Platform API Overview

官方文档：`https://developer.zhihu.com/docs?key=authorization`（SPA 页面，若无法抓取则取 JSON：`curl -L 'https://developer.zhihu.com/console/api/v2/docs'`）。

Snapshot: 2026-06-08。

## 官方文档索引

| Category | Key | Tab |
| --- | --- | --- |
| guide | `authorization` | 鉴权 |
| api | `zhihu_search` | 知乎搜索 API |
| api | `hot_list` | 知乎热榜 API |
| api | `global_search` | 全网搜索 API |
| api | `zhida` | 直答 API |
| mcp | `global_search_mcp` | 全网搜索 MCP |
| mcp | `hot_list_mcp` | 知乎热榜 MCP |
| mcp | `zhihu_search_mcp` | 知乎搜索 MCP |
| mcp | `zhida_mcp` | 直答 MCP |

## 端点 Reference

每个端点自包含 API 规格、脚本用法和 curl 示例：

| 端点 | Reference |
| --- | --- |
| `zhihu_search` | `references/zhihu-search.md` |
| `hot_list` | `references/hot-list.md` |
| `global_search` | `references/global-search.md` |
| `zhida` | `references/zhida.md` |
| MCP | `references/mcp.md` |

## 认证

```text
Authorization: Bearer <your_...amp: <unix_seconds>
Content-Type: application/json
```

- Access Secret 从 `https://developer.zhihu.com/profile` 获取
- 服务端校验 `Authorization` 和 `X-Request-Timestamp`
- `X-Request-Timestamp` 为秒级 Unix 时间戳

## 环境变量

| Variable | Required | Default | Notes |
| --- | --- | --- | --- |
| `ZHIHU_ACCESS_SECRET` | Yes | — | Bearer auth token |
| `ZHIHU_OPENAPI_BASE_URL` | No | `https://developer.zhihu.com` | 基础 URL |
| `ZHIHU_ZHIHU_SEARCH_URL` | No | — | 覆盖 zhihu_search 端点 |
| `ZHIHU_HOT_LIST_URL` | No | — | 覆盖 hot_list 端点 |
| `ZHIHU_GLOBAL_SEARCH_URL` | No | — | 覆盖 global_search 端点 |
| `ZHIHU_ZHIDA_URL` | No | — | 覆盖 zhida 端点 |

单端点覆盖优先于 `ZHIHU_OPENAPI_BASE_URL`。

## 通用错误码

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `10001` | Parameter error |
| `20001` | Auth failure |
| `30001` | Frequency limit |
| `90001` | Internal error |
