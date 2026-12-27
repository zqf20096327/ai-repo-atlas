# lsliwko/session-master-kit

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lsliwko/session-master-kit) · 个人维护

**多 agent 编码会话的零依赖协调器：主锁、任务账本与仪表盘**

以 Python 脚本形式提供的多 agent 协调工具：通过 master-session 锁选举唯一主会话，agent 注册表按 PID 跟踪运行中的会话，任务/问题写入 append-only 的 docs/ledger.jsonl，并通过各宿主的 hooks 模板强制执行项目规则。内置本地文档/代码搜索索引以替代整文件读取，仪表盘展示 token 用量、费用估算、提供商配额与 RAG 检索指标。声明支持 11 种宿主，零依赖本地 Web UI 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- master-session 锁与交接机制，选举产生唯一主会话
- 任务/问题账本（docs/ledger.jsonl）由 hooks 强制 master-only 写入
- 零依赖本地仪表盘展示 token、费用与配额阈值告警
- 本地文档与代码搜索索引替代整文件读取

## 适用场景

- 多个 Claude Code/Gemini/Codex 会话同时改一个项目时协调任务
- 按任务组、模型、提供商统计 token 与费用开销
- 为不同宿主配置 hooks 强制项目规则

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Coordination for many **Claude Code**, **Gemini (Antigravity IDE/App/CLI & Gemini CLI)**, **GPT (OpenAI Codex)**, **
> L108: - **Master lock + handover.** The newest session claims the lock (election if none is alive); slim handover templa

## 星数曲线

```mermaid
xychart-beta
    title "lsliwko/session-master-kit 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8 --> 16
    line [9, 12, 13, 14, 15, 15]
```

2026-12-14 9 → 2026-12-27 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8bb2ace2bc99` · [字段定义](../../DATASET.md)*
