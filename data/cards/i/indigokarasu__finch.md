# indigokarasu/finch

⭐ 32 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/indigokarasu/finch) · [官网](https://github.com/indigokarasu/ocas-finch) · 个人维护

**AI agent 会话历史挖掘器：捕捉纠错与突破信号以自改进**

OCAS 套件中的自我改进编排器：扫描会话转录以提取纠错、Always/Never 指令、突破与方法论等学习信号，并按类型分流——指令经 memory_guard.py 写入 MEMORY.md，技能补丁暂存待 ocas-fellow 审查，用户级信号写入 Chronicle。同时压缩 MEMORY.md 控制字符上限、跟踪进行中任务并扫描系统健康。仅观察与记录，不执行任务、不读取邮件/日历/Drive（3.3.0 起）。依赖 Hermes Agent 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从会话转录挖掘纠错、指令、突破与方法论信号并自动分流
- MEMORY.md 压缩以保持在字符上限内且不丢失指令
- finch:track 记录项目/进行中任务/todos 到 tracker.json 与 tracker.md
- finch:dry-run 全流程演练不写入任何内容

## 适用场景

- 让 agent 系统从历史会话中积累行为模式并减少人工记录
- 控制 MEMORY.md 体积同时保留关键指令
- 跟踪分散在会话、日志、看板中的进行中任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Finch — OCAS self-improvement orchestrator
> L9: Skills drift. Finch catches the drift: it scans session transcripts for corrections, directives, breakthroughs and m
> L49: Hermes Agent runtime. Reads session transcripts, journals, logs and MEMORY.md from the active profile.

## 星数曲线

```mermaid
xychart-beta
    title "indigokarasu/finch 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-24 31 → 2026-12-23 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `226a27581af5` · [字段定义](../../DATASET.md)*
