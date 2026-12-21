# cognicore-dev/cognicore-env

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/cognicore-dev/cognicore-env) · [官网](https://www.cognicoree.tech/) · 组织维护

**为 AI 编码 agent 提供本地持久记忆与会话交接的 MCP 服务器**

面向 Claude Code 与 Codex 等 AI 编码 agent 的本地会话记忆系统：hooks 在会话结束时提取决策、待办、事实与具体值，保存于本机 SQLite；重开项目时启动钩子生成约 700 token 的简报，agent 可通过 cognicore_recall 等工具多跳检索。以 MCP 服务器形式提供 10 个工具，默认本地运行无需模型 API key，保存前对检测到的密钥做脱敏；可选托管同步与基于 Anthropic API 的 AI 压缩（默认关闭）。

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

- MCP 服务器提供 10 个记忆/会话/项目工具，支持 Claude Code、Codex、Cursor、VS Code、Cline、Windsurf
- BM25 + 多跳检索在进程内运行，无需向量数据库与嵌入服务
- 本地 SQLite 存储，保存前自动脱敏检测到的密钥
- 支持导入 ChatGPT 历史导出并检索、重建项目决策

## 适用场景

- 在 Claude Code 中开始的修复工作，换到 Codex 时恢复上下文继续
- 跨会话保存项目决策与规则并由团队在 PR 中评审
- 将 ChatGPT 历史对话导入本地档案进行检索与时间线追溯
- 在自研 Python agent 中直接接入记忆存储与检索 SDK

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first session memory for Claude Code and Codex**
> L44: 1. **Capture.** At the end of a coding session, hooks extract decisions, open tasks, facts, and exact values such a
> L48: Local session memory lives in SQLite under `~/.cognicore/mcp`. Capture uses conversation text and edited file paths

## 星数曲线

```mermaid
xychart-beta
    title "cognicore-dev/cognicore-env 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 84 --> 101
    line [85, 86, 87, 88, 89, 91, 93, 94, 96, 97, 98, 100]
```

2026-11-22 85 → 2026-12-21 100（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9e7ae69eff2c` · [字段定义](../../DATASET.md)*
