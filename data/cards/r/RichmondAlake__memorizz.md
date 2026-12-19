# RichmondAlake/memorizz

⭐ 803 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/RichmondAlake/memorizz) · [官网](https://github.com/RichmondAlake/memorizz) · 个人维护

**为 AI agent 提供持久记忆层的 Python 框架**

Memorizz 是连接持久记忆、模型、提示与推理的 Python 框架，提供情景/语义/程序/短期/共享五类记忆，支持按 agent、用户、会话隔离存储，可接入 MongoDB、Oracle、Notion 及本地文件系统作为存储后端。除 SDK 外提供 CLI、本地 Web UI、MCP server，并可作为 Codex 与 Claude Code 的插件共享项目记忆；内置持续学习循环、技能蒸馏与可撤销的遗忘机制。需 Python 3.10+，许可为 PolyForm Noncommercial 1.0.0，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类记忆（情景/语义/程序/短期/共享）与按 agent、用户、会话隔离
- 可插拔存储后端：本地文件系统、MongoDB、Oracle、Notion
- 内置 CLI、本地 Web UI，并可暴露为 MCP server 或安装为 Codex/Claude Code 插件
- 持续学习循环将成功的工具流程蒸馏为可复用技能，遗忘机制可撤销

## 适用场景

- 让跨会话的 agent 记住用户偏好与历史交互
- 用记忆插件为 Codex/Claude Code 保留项目上下文与会话摘要
- 多 agent 协作时共享工作区与工具箱记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memorizz is a Python framework that connects persistent memory, models, prompts,
> L78: - **Interfaces:** use the Python SDK, interactive CLI, local web UI, or expose
> L117: memorizz plugin install codex          # or: memorizz plugin install claude-code

## 星数曲线

```mermaid
xychart-beta
    title "RichmondAlake/memorizz 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 790 --> 805
    line [792, 791, 794, 795, 798, 801, 803, 804, 803, 803]
```

2026-11-20 792 → 2026-12-19 803（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `89bcbb0467df` · [字段定义](../../DATASET.md)*
