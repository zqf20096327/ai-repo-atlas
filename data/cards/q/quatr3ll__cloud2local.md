# quatr3ll/cloud2local

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/quatr3ll/cloud2local) · 个人维护

**把云端编码代理的会话日志变为本地可检索的 MCP 记忆**

一个 CLI 工具与 MCP 服务器：导入本机上已有的 Claude Code、Codex CLI、OpenCode、Gemini CLI 会话日志（及 Markdown 笔记），过滤噪声后切分为卡片并构建 SQLite FTS5 索引；可在终端用 c2l search 检索，也可作为 MCP 服务器（c2l-mcp，stdio）让本地模型查询历史决策。关键词检索无需模型、GPU 或 API key；可选接入 llama.cpp 本地 GGUF 或 OpenAI 兼容嵌入端点启用混合检索。导入器会掩码常见密钥模式。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 导入 Claude Code/Codex/OpenCode/Gemini CLI 会话日志并构建 SQLite FTS5（BM25）索引
- c2l-mcp 以 stdio 运行，提供 memory_search/memory_get/memory_stats 工具
- 可选 llama.cpp 本地 GGUF 或 OpenAI 兼容嵌入端点启用混合检索
- 关键词检索无需模型、GPU 或 API key

## 适用场景

- 切换到本地模型后查询此前云端编码会话中的历史决策原因
- 在终端按关键词搜索自己多年积累的编码会话记录
- 把 Claude Code/Codex 等会话作为 MCP 记忆接入 OpenCode 等客户端
- 将 Markdown 笔记与项目文档一并建立独立索引供模型检索

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Let your local model look up decisions buried in old coding sessions.** Import the logs already on your machine, s
> L59: ## Connect a local model over MCP
> L83: - **Searching across languages or paraphrasing?** Add a local GGUF via llama.cpp or an OpenAI-compatible embedding 

## 星数曲线

```mermaid
xychart-beta
    title "quatr3ll/cloud2local 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5ac7bd967680` · [字段定义](../../DATASET.md)*
