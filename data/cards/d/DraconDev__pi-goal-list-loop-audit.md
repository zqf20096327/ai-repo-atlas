# DraconDev/pi-goal-list-loop-audit

⭐ 31 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/DraconDev/pi-goal-list-loop-audit) · [官网](https://pi.dev/packages/pi-goal-list-loop-audit) · 个人维护

**为 Pi 编码 agent 提供目标监督、独立审计与中断恢复的扩展**

GLLA 是 Pi 编码 agent 的扩展包，把长期工作转为受监督流程：确认目标与验收标准后跨回合持续推进，将目标、进度与完成声明持久化到磁盘；独立审计进程在实现会话之外核查完成声明，被驳回的声明回到工作队列。提供 /goal（单一目标）、/list（工作池队列）、/loop（重复改进或按规格建项目）三种工作形态，含状态恢复、回退链、自动压缩与资源消耗提示。要求 Pi >=0.84.2 与 Node 22.19+，通过 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立审计进程在实现会话外核查完成声明，驳回即返工
- /goal、/list、/loop 三种工作形态与命令集
- 持久化状态与有界恢复：中断、provider 失败、压缩均按类型区分处理
- 自动压缩器在安全边界机会式压缩上下文并从持久状态重建

## 适用场景

- 跨多子系统的功能开发或迁移，需要跨回合持续推进
- 按 SPEC.md 从规格构建项目并逐项验证需求
- 导入 backlog 清单逐项审计完成
- 无人值守的长运行任务，设置循环边界与恢复策略

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: pi install npm:pi-goal-list-loop-audit
> L32: - **Pi `>=0.84.2 <2.0.0`** — works with the 0.x line and every 1.x release.
> L47: GLLA supplies that supervision inside Pi.

## 星数曲线

```mermaid
xychart-beta
    title "DraconDev/pi-goal-list-loop-audit 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-11-22", "2026-11-23", "2026-12-09"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-10 28 → 2026-12-09 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `88cd891eb050` · [字段定义](../../DATASET.md)*
