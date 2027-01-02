# TheSylvester/crispy-recall

⭐ 15 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/TheSylvester/crispy-recall) · [官网](https://recall.thesylvester.ca) · 个人维护

**给 Claude Code/Codex 提供本地会话记录记忆检索的 CLI 工具**

Index Claude Code、Codex 和 Gemini (Antigravity CLI) 生成的 JSONL 会话日志，写入本地 SQLite（FTS5 全文索引 + Nomic Embed Text v1.5 本地向量），通过混合检索与 rank fusion 支持自然语言提问或 CLI 搜索历史会话；支持按 UUID 续接会话、从 commit/blame 回溯到产生它的对话。安装时自动回填已有日志。限制：卫星模式为实验性预发布，commit/blame 归因不覆盖 Gemini 记录。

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

- FTS5 关键词与本地语义向量混合检索，rank fusion 合并结果
- Nomic Embed Text v1.5 经 llama.cpp 本地生成嵌入，无外部 API 调用
- recall --blame/--commit 从代码行回溯到产生它的会话
- hub-satellite 多机模式，卫星上传记录并搜索中心数据库

## 适用场景

- 开新会话时让 agent 检索上次会话的决策与未完成工作
- 从一段代码回溯到讨论它的历史对话
- 在删除原始记录后仍可检索 30 天前的会话内容
- 多台机器共享同一份编码会话历史

## 场景标签

`Agent 记忆` `RAG` `语义搜索` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L5: Recall lets Claude Code, Codex and Gemini (Antigravity CLI) look up your past conversations, so you can start a new 
> L9: Under the hood, Recall indexes the JSONL conversation logs that Claude Code, Codex and Gemini (Antigravity CLI) alre
> L239: 1. Stop and SubagentStop hooks index conversation text as turns finish.

## 星数曲线

```mermaid
xychart-beta
    title "TheSylvester/crispy-recall 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7bfeb479cb99` · [字段定义](../../DATASET.md)*
