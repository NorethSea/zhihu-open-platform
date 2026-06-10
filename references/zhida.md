# zhida — 知乎直答

知乎直答模型端点，OpenAI Chat Completions 兼容格式。

认证要求 Bearer token，见主 `SKILL.md` Auth 部分。可选环境变量：`ZHIHU_ZHIDA_URL`（覆盖端点）、`ZHIHU_OPENAPI_BASE_URL`（覆盖基础 URL）。

## API 规格

```
POST https://developer.zhihu.com/v1/chat/completions
```

### 请求 Body

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `model` | String | Yes | `zhida-fast-1p5`、`zhida-thinking-1p5`、`zhida-agent` |
| `messages` | Array[Message] | Yes | Chat messages |
| `stream` | Bool | No | 默认 `false` |

Message：

| Name | Type | Required |
| --- | --- | --- |
| `role` | String | Yes |
| `content` | String | Yes |

### 模型说明

| Model | 说明 |
| --- | --- |
| `zhida-fast-1p5` | 快速日常问答 |
| `zhida-thinking-1p5` | 深度推理模型 |
| `zhida-agent` | 智能检索与回答 |

### 响应

- `stream=false`：JSON chat completion
- `stream=true`：`text/event-stream`
- 非流式 choice 可能包含 `message.reasoning_content` 和 `message.content`

## 脚本调用

```bash
python3 scripts/zhida.py '{"model":"zhida-fast-1p5","messages":[{"role":"user","content":"如何理解 rave 文化"}]}'
```

**输入：**

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `model` | Yes | String | `zhida-fast-1p5`、`zhida-thinking-1p5`、`zhida-agent` |
| `messages` | Yes | Array | OpenAI 风格 chat messages |

**归一化输出：**

```json
{
  "code": 0,
  "id": "chatcmpl-xxx",
  "model": "zhida-fast-1p5",
  "content": "生成的回答文本...",
  "reasoning_content": "推理过程...",
  "finish_reason": "stop"
}
```

## curl 调用

```bash
curl -X POST 'https://developer.zhihu.com/v1/chat/completions' \
  -H "Authorization: Bearer $ZHIHU...ET" \
  -H "X-Request-Timestamp: $(date +%s)" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "zhida-fast-1p5",
    "messages": [{"role": "user", "content": "如何理解 rave 文化"}],
    "stream": false
  }'
```
