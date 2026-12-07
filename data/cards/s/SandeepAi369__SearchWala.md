# SandeepAi369/SearchWala

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/SandeepAi369/SearchWala) · [官网](https://sandeepai369.github.io/SearchWala/) · 个人维护

**本地运行的元搜索与网页抓取 MCP 服务器，生成带引用的答案**

用 Rust 编写的单二进制程序，聚合 19 个搜索引擎做共识排序，读取网页全文后生成带可点击引用的答案，可不接任何 LLM 运行。内置零依赖 MCP 服务器，可通过 stdio 或 Streamable HTTP 接入各类 AI 客户端与 agent。聊天记录存于本地 SQLite，默认仅监听 127.0.0.1，搜索无需 API key；提供 Fast/Auto/Deep/Study/Academic 五种模式，语音朗读依赖 edge-tts。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个搜索引擎并行检索，按独立索引共识排序
- 内置零依赖 MCP 服务器，一条命令接入 AI 客户端
- 不接 LLM 仍可获得排名来源与逐字快答
- 聊天记录本地 SQLite 存储，可配置记忆轮数

## 适用场景

- 为 AI agent 提供多引擎共识搜索与网页提取工具
- 本地隐私环境下的带引用问答检索
- 学术模式下检索 OpenAlex 与 arXiv 文献
- 按域名过滤做聚焦式资料抓取

## 场景标签

`网页抓取` `RAG` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5: Ask a question or connect an AI agent. SearchWala searches 19 engines at once,
> L7: any LLM or none.
> L39: - **Built-in MCP server (zero dependencies).** Plug SearchWala into Claude, Cursor, VS Code, Antigravity, Gemini CL

## 星数曲线

```mermaid
xychart-beta
    title "SandeepAi369/SearchWala 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 36 --> 57
    line [37, 41, 43, 44, 45, 46, 48, 49, 51, 52, 53, 54, 55, 54, 55, 56, 56]
```

2026-11-02 37 → 2026-12-07 56（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6cda97873e48` · [字段定义](../../DATASET.md)*
