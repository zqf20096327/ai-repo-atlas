# cognicore-dev/cognicore-env

⭐ 87 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/cognicore-dev/cognicore-env) · [官网](https://www.cognicoree.tech/) · 组织维护

**为 Claude Code/Codex 提供本地会话记忆与续接的 MCP 工具**

以本地 SQLite 存储编码会话记忆的工具：会话结束时由 hooks 抽取决策、待办与关键值，重开项目时启动 hook 供给约 700 token 的简报，agent 可通过 recall 工具检索细节；检索在进程内完成，默认规则抽取器无需模型 API key。按 Git 仓库分组会话，保存前对检测到的密钥做脱敏。提供 CLI、本地 MCP 服务器、Python SDK、可选托管同步，并支持导入 ChatGPT 导出的历史对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话间的本地记忆续接：启动 hook 生成带预算的简报，recall 工具补充检索
- BM25 + 多跳检索在进程内运行，无需向量库或 embedding 服务
- MCP server 提供 10 个工具，兼容任意 MCP 客户端
- 可导入 ChatGPT ZIP/JSON 导出并按项目检索、回溯来源

## 适用场景

- 在 Claude Code 与 Codex 之间交接未完成的任务与上下文
- 给自研 Python agent 接入可检索的本地记忆库
- 把 ChatGPT 历史导出整理为可检索的项目决策档案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first session memory for Claude Code and Codex**
> L32: 1. **Capture.** At the end of a coding session, hooks extract decisions, open tasks, facts, and exact values such a
> L71: |Another MCP client|Configure the local server or add the hosted endpoint|Use the memory tools from your client|

## 星数曲线

```mermaid
xychart-beta
    title "cognicore-dev/cognicore-env 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-27", "2026-11-28"]
    y-axis "stars" 79 --> 88
    line [81, 80, 81, 82, 83, 84, 85, 86, 87]
```

2026-10-26 81 → 2026-11-28 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5f5a8a98f303` · [字段定义](../../DATASET.md)*
