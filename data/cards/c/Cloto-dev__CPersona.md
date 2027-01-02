# Cloto-dev/CPersona

⭐ 169 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Cloto-dev/CPersona) · [官网](https://cpersona.cloto.dev/) · 组织维护

**为 MCP 客户端 agent 提供本地 SQLite 长期记忆的服务器**

一个 MCP 服务器，让 Claude Code、Codex、Claude Desktop、Cursor、VS Code 等 MCP 客户端跨会话记住决策与上下文。存储于单个本地 SQLite 文件，无账号无云服务；存储与召回过程不调用生成式模型，由 agent 自己写摘要。检索并行运行向量、全文与关键词搜索，支持日文等无空格文字；reconstruct 工具引用存储记录实现可溯源回答；无嵌入服务器时降级为关键词搜索并明示。带只读 dashboard 查看存储内容，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 SQLite 文件本地存储，可 sqlite3 .backup 复制
- 向量/全文/关键词三路并行检索，覆盖精确标识符与 CJK 文本
- reconstruct 引用存储记录，回答可溯源
- 无嵌入服务器时降级为关键词搜索并在每次召回时声明

## 适用场景

- 让编码 agent 在新会话中延续上次的决策与上下文
- 把 ChatGPT/Gemini/Claude memory、MEMORY.md、Obsidian 等既有记忆迁移到本地
- 多 agent 多项目共享一个记忆库并按 project_id/channel 隔离

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Long-term memory for AI agents, in one SQLite file you own.**
> L5: CPersona is an MCP server that lets Claude Code, Codex, Claude Desktop, Cursor, VS Code
> L23: - **No language model inside.** CPersona never calls a generative model to store or recall.

## 星数曲线

```mermaid
xychart-beta
    title "Cloto-dev/CPersona 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 182
    line [12, 13, 14, 32, 157, 167, 167]
```

2026-12-04 12 → 2027-01-02 167（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f476f4530ea3` · [字段定义](../../DATASET.md)*
