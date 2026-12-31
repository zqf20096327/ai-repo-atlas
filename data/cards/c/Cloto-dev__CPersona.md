# Cloto-dev/CPersona

⭐ 157 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Cloto-dev/CPersona) · [官网](https://cpersona.cloto.dev/) · 组织维护 · 中文 README

**MCP 服务器：为 AI agent 提供单文件 SQLite 本地长期记忆**

以 MCP 服务器形式运行，供 Claude Code、Codex、Claude Desktop、Cursor、VS Code 等客户端跨会话读写记忆。存储于单个本地 SQLite 文件，无需账号、云或外部数据库；不调用生成式模型，由 agent 写入摘要、CPersona 负责保存与检索。检索层并置向量、全文与关键词搜索以覆盖精确标识符，无嵌入服务器时降级为关键词搜索并在每次召回时声明。提供只读 dashboard 查看存储内容，支持从 ChatGPT/Gemini/Obsidian 等迁移既有记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 SQLite 文件本地存储，sqlite3 .backup 即可备份
- 不内置生成式模型；reconstruct 引用支撑每条答案的存储记录
- 向量 + 全文 + 关键词三路检索，支持日文等无空格文字
- 内置只读 dashboard；嵌入服务缺失时显式报告降级

## 适用场景

- 让编码 agent 跨会话记住决策原因与上次结果
- 多个 agent/项目通过 project_id 与 channel 共享一套记忆库
- 把散落在 ChatGPT 记忆、MEMORY.md、Obsidian 里的既有记忆迁入本地

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: CPersona is an MCP server that lets Claude Code, Codex, Claude Desktop, Cursor, VS Code
> L23: - **No language model inside.** CPersona never calls a generative model to store or recall.
> L78: Memories are kept per agent, and `project_id` and `channel` let several agents and projects share

## 星数曲线

```mermaid
xychart-beta
    title "Cloto-dev/CPersona 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 171
    line [10, 11, 12, 13, 14, 32, 157]
```

2026-12-02 10 → 2026-12-31 157（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `968a67017051` · [字段定义](../../DATASET.md)*
