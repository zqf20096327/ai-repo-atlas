# GuyMannDude/mnemo-cortex

⭐ 162 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/GuyMannDude/mnemo-cortex) · [官网](https://projectsparks.ai) · 个人维护

**为 AI agent 提供本地持久记忆与跨 agent 共享的 MCP 服务器**

以 MCP 服务器形式为 AI agent 提供本地持久记忆：保存时自动分类为 Tier-1 提炼笔记与 Tier-2 会话日志两层，召回走语义搜索与结构化事实键值存储，并附带记忆账本防篡改校验、隔夜整理（dreaming）、USB 加密同步和 agent 间消息总线。支持 Claude Code/Desktop、ChatGPT（经 gate）及任何 stdio MCP 客户端。安装通过 robot-install.sh 非交互脚本或 .mcpb 包，SQLite FTS5 做文档索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层记忆：Tier-1 分类提炼笔记优先召回，Tier-2 保留原始会话日志
- 跨 agent 隔夜整理与 USB 加密同步（可选 AES-256）
- 结构化事实键值存储，带三态置信度与亚毫秒精确查找
- 记忆账本提供防篡改校验链

## 适用场景

- 让多个 agent 在本机共享同一份持久记忆
- 为本地 LLM（Ollama/llama.cpp 等）接入记忆能力
- 在不暴露服务器到公网的前提下给 Custom GPT 加记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: MCP server
> L84: Mnemo Cortex gives AI agents persistent, local, cross-agent memory. It captures what happened, recalls what matters
> L127: **Supported:** Claude Code, Claude Desktop, OpenAI Codex CLI, and **any local MCP client that speaks stdio transpo

## 星数曲线

```mermaid
xychart-beta
    title "GuyMannDude/mnemo-cortex 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-21", "2026-11-30", "2026-12-05"]
    y-axis "stars" 158 --> 163
    line [159, 160, 161, 162, 162]
```

2026-11-02 159 → 2026-12-05 162（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d11f17d16bc4` · [字段定义](../../DATASET.md)*
