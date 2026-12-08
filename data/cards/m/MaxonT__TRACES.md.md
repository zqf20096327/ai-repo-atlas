# MaxonT/TRACES.md

⭐ 37 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/MaxonT/TRACES.md) · [官网](https://maxont.github.io/TRACES.md/) · 个人维护

**记录 AI agent 执行轨迹的开放格式与 CLI，用于错误分析**

TRACES.md 定义一种开放文本格式，为 AI agent 的每次工具调用、命令及结果记录一行客观日志（含失败），每个任务一个追加式文件，并提供 traces CLI 执行 init/run/append/validate/stats/fmt 等操作；validate 可检测隐瞒失败的记录，stats 输出按 agent 与工具的失败率，支持 Markdown 与 JSONL 双向转换。面向运行 coding agent 的开发者，仅依赖 Python 3.9+ 标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务一个追加式 trace 文件，逐行记录时间、工具、动作与结果
- traces validate 检测隐瞒失败的记录（如 ok 与非零退出码并存）
- Markdown 与 JSONL 两种格式经 traces fmt 无损互转，附 JSON Schema
- CLI 仅依赖 Python 3 标准库，提供 docker 运行方式

## 适用场景

- 分析 coding agent 执行任务时的报错与失败步骤
- 统计各 agent 与各工具的失败率
- 让 agent 每次任务留下可回放的操作记录以便自优化

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: TRACES.md is a simple, open format for recording what AI agents did.
> L23:  traces --help in a terminal: a gradient TRACES pixel logo, then the commands grouped as record, check, read and an
> L97: TRACES.md — a simple, open format for recording what AI agents did. It came out of running several coding agents (C

## 星数曲线

```mermaid
xychart-beta
    title "MaxonT/TRACES.md 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-12-02", "2026-12-08"]
    y-axis "stars" 20 --> 38
    line [21, 29, 30, 34, 36, 37, 37]
```

2026-11-08 21 → 2026-12-08 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5de45c7c81cb` · [字段定义](../../DATASET.md)*
