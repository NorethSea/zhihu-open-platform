# global_search — 全网搜索

通用网页内容搜索。**不要**用 `host=="zhihu.com"` 过滤——应使用 `zhihu_search`。

认证要求 Bearer token，见主 `SKILL.md` Auth 部分。可选环境变量：`ZHIHU_GLOBAL_SEARCH_URL`（覆盖端点）、`ZHIHU_OPENAPI_BASE_URL`（覆盖基础 URL）。

## API 规格

```
GET https://developer.zhihu.com/api/v1/content/global_search
```

### 请求参数

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Query` | String | Yes | 搜索关键词 |
| `Count` | Int32 | No | 默认 10，最大 20 |
| `Filter` | String | No | 高级筛选表达式，需 URL 编码 |
| `SearchDB` | String | No | `all`（默认）、`realtime`、`static` |

### Filter 语法

支持的字段：`host`、`publish_time`。

- `host` 支持 `==` 和 `!=`；字符串值用双引号
- `publish_time` 支持 `==`、`!=`、`>`、`>=`、`<`、`<=`；数值为秒级时间戳，不用引号
- `AND` 和 `OR` 必须大写，`AND` 优先级高于 `OR`
- 支持括号分组

示例：

```
host=="example.com"
host=="example.com" AND publish_time>=1778494631
(host=="example.com" OR host=="news.example.com") AND publish_time>1778494631
```

### 响应 Item 字段

基本同 `zhihu_search`：

```
Title, ContentType, ContentID, ContentText, Url,
CommentCount, VoteUpCount, AuthorName, AuthorAvatar,
AuthorBadge, AuthorBadgeText, EditTime,
CommentInfoList, AuthorityLevel
```

### 错误码

同 zhihu_search：`0` 成功，`10001` 参数错误，`20001` 鉴权失败，`30001` 频率限制，`90001` 内部错误。

## 脚本调用

```bash
python3 scripts/global-search.py '{"query":"人工智能","count":5,"search_db":"all"}'
```

带 filter：

```bash
python3 scripts/global-search.py '{"query":"人工智能","count":5,"filter":"host==\"example.com\"","search_db":"all"}'
```

**输入：**

| Field | Required | Type | Range |
| --- | --- | --- | --- |
| `query` | Yes | String | 非空 |
| `count` | No | Int | 1-20，默认 10 |
| `filter` | No | String | Filter 表达式（见上方语法） |
| `search_db` | No | String | `all`、`realtime`、`static`；默认 `all` |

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
      "edit_time": 1778494631
    }
  ]
}
```

## curl 调用

```bash
curl -G 'https://developer.zhihu.com/api/v1/content/global_search' \
  --data-urlencode 'Query=人工智能' \
  --data-urlencode 'SearchDB=all' \
  -d 'Count=5' \
  -H "Authorization: Bearer $ZHIHU...ET" \
  -H "X-Request-Timestamp: $(date +%s)" \
  -H 'Content-Type: application/json'
```

带 filter：

```bash
curl -G 'https://developer.zhihu.com/api/v1/content/global_search' \
  --data-urlencode 'Query=人工智能' \
  --data-urlencode 'Filter=host=="example.com" AND publish_time>=1778494631' \
  -d 'Count=5' \
  -H "Authorization: Bearer $ZHIHU...ET" \
  -H "X-Request-Timestamp: $(date +%s)" \
  -H 'Content-Type: application/json'
```
