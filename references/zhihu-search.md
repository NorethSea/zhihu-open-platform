# zhihu_search — 知乎站内搜索

搜索知乎问题、回答、文章。

认证要求 Bearer token，见主 `SKILL.md` Auth 部分。可选环境变量：`ZHIHU_ZHIHU_SEARCH_URL`（覆盖端点）、`ZHIHU_OPENAPI_BASE_URL`（覆盖基础 URL）。

## API 规格

```
GET https://developer.zhihu.com/api/v1/content/zhihu_search
```

### 请求参数

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Query` | String | Yes | 不能为空 |
| `Count` | Int32 | No | 默认 10，最大 10；`<=0` 回退到 10，`>10` 截断到 10 |

### 响应 Data

| Field | Type | Notes |
| --- | --- | --- |
| `HasMore` | Bool | 当前实现固定为 `false` |
| `SearchHashId` | String | 搜索请求标识 |
| `Items` | Array[Item] | 搜索结果列表 |
| `EmptyReason` | String | 可选空结果原因 |

### Item 字段

```
Title, ContentType, ContentID, ContentText, Url,
CommentCount, VoteUpCount, AuthorName, AuthorAvatar,
AuthorBadge, AuthorBadgeText, EditTime,
CommentInfoList, AuthorityLevel, RankingScore
```

### 错误码

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `10001` | Parameter error |
| `20001` | Auth failure |
| `30001` | Frequency limit |
| `90001` | Internal error |

## 脚本调用

```bash
python3 scripts/zhihu-search.py '{"query":"如何理解 rave 文化","count":5}'
```

**输入：**

| Field | Required | Type | Range |
| --- | --- | --- | --- |
| `query` | Yes | String | 非空 |
| `count` | No | Int | 1-10，默认 10 |

**归一化输出：**

```json
{
  "code": 0,
  "message": "success",
  "item_count": 5,
  "items": [
    {
      "title": "...",
      "url": "https://...",
      "author_name": "...",
      "summary": "...",
      "vote_up_count": 100,
      "comment_count": 5,
      "edit_time": 1778494631
    }
  ]
}
```

## curl 调用

```bash
curl -G 'https://developer.zhihu.com/api/v1/content/zhihu_search' \
  --data-urlencode 'Query=RAG 评测' \
  -d 'Count=5' \
  -H "Authorization: Bearer $ZHIHU...ET" \
  -H "X-Request-Timestamp: $(date +%s)" \
  -H 'Content-Type: application/json'
```
