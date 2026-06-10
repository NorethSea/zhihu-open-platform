# zhihu-open-platform

通过[知乎开放平台](https://developer.zhihu.com)官方 API 访问知乎内容的 AI Agent Skill——不依赖浏览器 cookie、不搞逆向、不爬虫。

支持：知乎搜索、热榜、全网搜索、知乎直答。

## 这是什么

一份教 AI Agent（Hermes、Claude Code、Codex 等）如何调用知乎官方 REST 和 MCP 端点的 skill 定义。Agent 读 `SKILL.md` 判断用哪个端点，再到 `references/official-api.md` 查参数、响应字段和错误码。

## 覆盖的端点

| 端点 | 用途 |
| --- | --- |
| `zhihu_search` | 搜索知乎问题、回答、文章 |
| `hot_list` | 知乎实时热榜 |
| `global_search` | 全网搜索（非知乎专用） |
| `zhida` | 知乎直答（LLM 驱动） |

MCP 端点详见 reference 文档。

## 安装

Hermes Agent：

```bash
cp -r zhihu-open-platform ~/.hermes/skills/
# 或软链接：
ln -s $(pwd)/zhihu-open-platform ~/.hermes/skills/
```

多 Agent 共享：

```bash
cp -r zhihu-open-platform ~/.agents/skills/
```

## 配置

1. 从 https://developer.zhihu.com/profile 获取 Access Secret
2. 通过环境变量设置：

   ```bash
   export ZHIHU_ACCESS_SECRET=your_...e
   ```

   或在 skill 目录创建本地 `.env`：

   ```bash
   echo 'ZHIHU_ACCESS_SECRET=***' > <skill-dir>/.env
   chmod 600 <skill-dir>/.env
   ```

## 文件结构

```
zhihu-open-platform/
├── SKILL.md                    # Skill 正文（使用场景、鉴权、决策逻辑）
├── references/
│   └── official-api.md         # 完整 API 参考（参数、字段、错误码、curl 示例、MCP）
└── agents/
    └── openai.yaml             # OpenAI Agents SDK 接口配置
```

## 依赖

- [知乎开放平台](https://developer.zhihu.com) 账号及 Access Secret
- 支持 skill 文件的 AI Agent 平台（Hermes、OpenAI Agents SDK 等）

## License

MIT
