# zhihu-open-platform

通过[知乎开放平台](https://developer.zhihu.com)官方 API 访问知乎内容的 AI Agent Skill——不依赖浏览器 cookie、不搞逆向、不爬虫。

支持：知乎搜索、热榜、全网搜索、知乎直答。附带 Python 脚本，设置一个环境变量即可用。

## 快速使用

```bash
# 1. 设置 Access Secret（从 https://developer.zhihu.com/profile 获取）
export ZHIHU_ACCESS_SECRET=your_...e

# 2. 直接跑脚本
python3 scripts/zhihu-search.py '{"query":"RAG 评测","count":5}'
python3 scripts/hot-list.py '{"limit":10}'
python3 scripts/global-search.py '{"query":"人工智能","count":5}'
python3 scripts/zhida.py '{"model":"zhida-fast-1p5","messages":[{"role":"user","content":"如何理解 rave 文化"}]}'
```

所有脚本 Python stdlib-only，零依赖，输出归一化 JSON。

## 覆盖的端点

| 端点 | 脚本 | 用途 |
| --- | --- | --- |
| `zhihu_search` | `scripts/zhihu-search.py` | 搜索知乎问题、回答、文章 |
| `hot_list` | `scripts/hot-list.py` | 知乎实时热榜 |
| `global_search` | `scripts/global-search.py` | 全网搜索（非知乎专用） |
| `zhida` | `scripts/zhida.py` | 知乎直答（LLM 驱动） |

MCP 端点详见 `references/mcp.md`。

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

### 必需

| 变量 | 说明 |
| --- | --- |
| `ZHIHU_ACCESS_SECRET` | Bearer auth token，从 https://developer.zhihu.com/profile 获取 |

### 可选

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `ZHIHU_OPENAPI_BASE_URL` | `https://developer.zhihu.com` | 所有端点的基础 URL |
| `ZHIHU_ZHIHU_SEARCH_URL` | — | 覆盖 zhihu_search 端点 |
| `ZHIHU_HOT_LIST_URL` | — | 覆盖 hot_list 端点 |
| `ZHIHU_GLOBAL_SEARCH_URL` | — | 覆盖 global_search 端点 |
| `ZHIHU_ZHIDA_URL` | — | 覆盖 zhida 端点 |

也可以在 skill 目录创建本地 `.env`：

```bash
echo 'ZHIHU_ACCESS_SECRET=***' > <skill-dir>/.env
chmod 600 <skill-dir>/.env
```

## 文件结构

```
zhihu-open-platform/
├── SKILL.md                    # Skill 正文（决策逻辑、鉴权、错误处理）
├── scripts/
│   ├── zhihu-search.py         # 知乎搜索脚本
│   ├── hot-list.py             # 热榜脚本
│   ├── global-search.py        # 全网搜索脚本
│   └── zhida.py                # 直答脚本
├── references/
│   ├── official-api.md         # API 概览（认证、环境变量、通用错误码）
│   ├── zhihu-search.md         # 知乎搜索（API 规格 + 脚本 + curl）
│   ├── hot-list.md             # 热榜（API 规格 + 脚本 + curl）
│   ├── global-search.md        # 全网搜索（API 规格 + 脚本 + curl + Filter 语法）
│   ├── zhida.md                # 直答（API 规格 + 脚本 + curl）
│   └── mcp.md                  # MCP 端点参考
└── agents/
    └── openai.yaml             # OpenAI Agents SDK 接口配置
```

## 依赖

- [知乎开放平台](https://developer.zhihu.com) 账号及 Access Secret
- Python 3（脚本 stdlib-only，无 pip 依赖）
- 支持 skill 文件的 AI Agent 平台（Hermes、OpenAI Agents SDK 等）

## License

MIT
