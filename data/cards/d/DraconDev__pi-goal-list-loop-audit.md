# DraconDev/pi-goal-list-loop-audit

⭐ 30 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DraconDev/pi-goal-list-loop-audit) · [官网](https://pi.dev/packages/pi-goal-list-loop-audit) · 个人维护

**为 Pi 编码代理提供长期目标监督与完成审计的扩展**

GLLA 是 Pi 编码代理的扩展包，把大块工作变成可监督的持久流程：用户确认目标与验收标准后，代理跨多轮持续推进；目标、进度与完成声明保存在磁盘状态根目录，独立的审计进程在新的 Pi 会话中核对完成声明，被拒绝的声明退回继续工作。提供 /goal、/list、/loop、/loop respec 四种工作形态，覆盖单目标、待办队列、度量循环与按规范建项目。要求 Pi 0.84.2+ 与 Node 22.19+；审计器可运行 shell 命令，隔离性依赖宿主权限或容器。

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

- 独立审计进程在会话外核对完成声明，拒绝即退回工作
- /goal、/list、/loop、/loop respec 四种工作形态
- 持久化状态与中断恢复：暂停/等待/恢复、stale handle 记录
- 自动压缩器在安全边界处理长上下文，压缩后从持久状态重建目标

## 适用场景

- 让 Pi 持续推进跨子系统的功能开发或迁移并在完成后被审计
- 把 plan.md 导入为待办队列逐项验证处理
- 按 SPEC.md 驱动项目构建并对已验收能力做回归检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: pi install npm:pi-goal-list-loop-audit
> L32: - **Pi `>=0.84.2 <2.0.0`** — works with the 0.x line and every 1.x release.
> L47: GLLA supplies that supervision inside Pi.

## 星数曲线

```mermaid
xychart-beta
    title "DraconDev/pi-goal-list-loop-audit 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [31, 30, 30]
```

2026-12-04 31 → 2027-01-02 30（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9eefdc5f603d` · [字段定义](../../DATASET.md)*
