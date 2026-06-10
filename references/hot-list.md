# hot_list — 知乎热榜

获取知乎实时热榜，返回标题、链接、缩略图和摘要。

认证要求 Bearer token，见主 `SKILL.md` Auth 部分。可选环境变量：`ZHIHU_HOT_LIST_URL`（覆盖端点）、`ZHIHU_OPENAPI_BASE_URL`（覆盖基础 URL）。

当前官方文档说明仅返回问题和文章。

## API 规格

```
GET https://developer.zhihu.com/api/v1/content/hot_list
```

### 请求参数

| Name | Type | Required | Limit |
| --- | --- | --- | --- |
| `Limit` | Int32 | No | 默认 30，最大 30；无效值回退到 30 |

### 响应 Data

| Field | Type | Notes |
| --- | --- | --- |
| `Total` | Int64 | 实际返回数量 |
| `Items` | Array[Item] | 热榜条目 |

### Item 字段

```
Title, Url, ThumbnailUrl, Summary
```

注意：`ThumbnailUrl` 和 `Summary` 始终存在，无数据时为空字符串。

### 错误码

同 zhihu_search：`0` 成功，`10001` 参数错误，`20001` 鉴权失败，`30001` 频率限制，`90001` 内部错误。

## 脚本调用

```bash
python3 scripts/hot-list.py '{"limit":10}'
```

**输入：**

| Field | Required | Type | Range |
| --- | --- | --- | --- |
| `limit` | No | Int | 1-30，默认 30 |

**归一化输出：**

```json
{
  "code": 0,
  "message": "success",
  "total": 30,
  "item_count": 10,
  "items": [
    {
      "title": "...",
      "url": "https://...",
      "thumbnail_url": "https://...",
      "summary": "..."
    }
  ]
}
```

## curl 调用

```bash
curl -G 'https://developer.zhihu.com/api/v1/content/hot_list' \
  -d 'Limit=10' \
  -H "Authorization: Bearer $ZHIHU...ET" \
  -H "X-Request-Timestamp: $(date +%s)" \
  -H 'Content-Type: application/json'
```
