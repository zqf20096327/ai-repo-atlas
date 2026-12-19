# DraconDev/pi-goal-list-loop-audit

⭐ 30 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DraconDev/pi-goal-list-loop-audit) · [官网](https://pi.dev/packages/pi-goal-list-loop-audit) · 个人维护

**给 Pi coding agent 加长期任务监督：目标、队列与独立审计**

GLLA 是 Pi 编码代理的扩展包，把一项实质工作变成被监督的持久过程：用户确认目标与验收标准后，代理跨多轮持续推进，状态（目标、任务、证据、归档）落盘保存，中断后可按类别恢复；完成声明由独立的新进程审计员对照契约核验，被拒绝的声明回到工作队列而非被记为完成。提供 /goal、/list、/loop 等命令族，覆盖单目标、积压队列、指标循环与按规范建项目四种工作形态，并内置自动压缩与 bounded 恢复机制。需 Pi 0.84.2–2.0.0 与 Node 22.19+。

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

- 独立审计进程核验完成声明，拒绝的声明回到工作状态
- 四类工作形态：/goal 单目标、/list 队列、/loop 指标循环、/loop respec 按规范建项目
- 目标/队列/审计声明/归档持久化到磁盘，支持分类别恢复
- auto-compactor 在安全边界机会式压缩上下文，失败不等于完成

## 适用场景

- 让代理完成跨多个子系统、需要跨轮持续推进的功能或迁移
- 把 backlog 清单导入为可逐项审计、自动推进的工作池
- 按 SPEC.md 规范驱动项目构建并对需求逐项验证
- 长时间运行后中断恢复并保留证据记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: GLLA supplies that supervision inside Pi.
> L49: pauses and completion claims on disk. A separate auditor inspects the result
> L12: pi install npm:pi-goal-list-loop-audit

## 星数曲线

```mermaid
xychart-beta
    title "DraconDev/pi-goal-list-loop-audit 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 30, 30]
```

2026-11-20 29 → 2026-12-19 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `257b7224d110` · [字段定义](../../DATASET.md)*
