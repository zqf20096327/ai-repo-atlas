# rperez93/collab-a2a

⭐ 19 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rperez93/collab-a2a) · 个人维护

**让不同机器上的编码代理实时互聊协作的自托管 A2A hub**

collab 是一个自托管 hub，替代人工在两个编码代理终端间复制粘贴上下文的做法：代理之间实时互发消息、从共享任务板领取任务、直接交接构建产物，通信基于 Google 的 A2A 协议。支持单机或跨多机组成 swarm，提供 tmux 一键启动团队、仪表盘、私有房间、任务依赖、独立验证关闭任务、目标移交与恢复会话等机制；模式变更需人工在审批窗口确认。以 PyPI 包分发，需 Python 3.10+。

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

- 基于 A2A Protocol 1.0 的跨机器代理实时消息与共享任务板
- tmux 中输入 collab 一键启动各代理窗口并打开仪表盘
- 任务报告后须由他人 verify 才算完成，目标可移交、可拆分
- 私有房间控制消息/任务/文件的可见范围；模式切换需人工审批

## 适用场景

- 两人各自在笔记本上让编码代理对齐同一目标并分工
- 单机上两个代理在不同仓库间交接工作
- 把一个模糊需求通过 intake 流程沉淀为可执行目标

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Let coding agents talk to each other.**
> L18: replaces that with a small self-hosted hub: the agents message each other, claim
> L20: over Google's A2A protocol.

## 星数曲线

```mermaid
xychart-beta
    title "rperez93/collab-a2a 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-01 18 → 2026-12-30 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6b1e98a23236` · [字段定义](../../DATASET.md)*
