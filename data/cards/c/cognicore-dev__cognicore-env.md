# cognicore-dev/cognicore-env

⭐ 120 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/cognicore-dev/cognicore-env) · [官网](https://www.cognicoree.tech/) · 组织维护

**给 Claude Code/Codex 等 agent 提供本地持久会话记忆的 MCP 服务**

为 Claude Code 与 Codex 等 AI 编码代理提供本地优先的会话记忆：hook 在会话结束时提取决策、待办与精确值，存入本机 SQLite；重开项目时启动 hook 生成约 700 token 的简报，agent 可用 cognicore_recall 多跳检索细节。BM25 检索在进程内运行，无需向量库、嵌入服务或模型 API key。提供 MCP 服务器（本地/托管）、Python SDK、ChatGPT 历史导入与可选的 AI 压缩/托管同步。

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

- 本地 SQLite 存储会话交接，保存前对检测到的密钥脱敏
- BM25 + 多跳检索进程内运行，无需向量库与嵌入服务器
- MCP 服务器提供 10 个工具，支持本地与托管两种模式
- 可导入 ChatGPT 导出档案进行检索与决策追溯

## 适用场景

- 在 Claude Code 与 Codex 之间交接未完成的开发任务
- 团队通过 .cognicore/context.md 用 PR 审阅项目决策
- 检索并追溯历史 ChatGPT 对话中的结论来源

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first session memory for Claude Code and Codex**
> L44: 1. **Capture.** At the end of a coding session, hooks extract decisions, open tasks, facts, and exact values such a
> L48: Local session memory lives in SQLite under `~/.cognicore/mcp`. Capture uses conversation text and edited file paths

## 星数曲线

```mermaid
xychart-beta
    title "cognicore-dev/cognicore-env 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 85 --> 123
    line [88, 89, 91, 93, 94, 96, 97, 98, 100, 101, 102, 104, 111, 118, 119, 120, 120]
```

2026-12-04 88 → 2027-01-02 120（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `12f29fe609d0` · [字段定义](../../DATASET.md)*
