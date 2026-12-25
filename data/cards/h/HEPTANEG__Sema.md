# HEPTANEG/Sema

⭐ 117 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HEPTANEG/Sema) · 个人维护 · 中文 README

**面向长期连续性的持久记忆原生 AI 代理（Windows 优先）**

Sema 是一个以原创 Memory Engine 为核心的 AI 代理，将记忆、注意力、上下文构建与代理运行时作为同一系统设计。其记忆分层包括 Event Stream、STM、WM、Focus 与 LTM，并借鉴推荐系统的 Memory Push 自动评估与激活相关长期记忆，无需主代理显式调用召回工具。LTM 维护器为五阶段离线 ReAct 代理，通过确定性 Compiler 与原子提交写入存储。README 说明其为 Windows 优先的实验性项目，当前连续性限于工作区内，桌面端采用 Electron/React 加 Python 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Memory Engine 分层记忆：Event Stream/STM/WM/Focus/LTM 边界分离
- Memory Push 借鉴推荐系统自动激活相关长期记忆
- 五阶段 ReAct LTM Maintainer 离线整理，经确定性 Compiler 原子提交
- Dynamic Context Budget 按情境调整上下文分配

## 适用场景

- 在长期协作中让代理记住跨会话的事实与任务状态
- 需要保留原始证据、可审计与可更正记忆的场景
- 在 Windows 桌面环境体验持久记忆代理

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A persistent, memory-native AI agent.**
> L11: Sema is a Windows-first experimental AI agent built around an original Memory
> L270:                                +--> Windows Named Pipe --> Python Backend/Core

## 星数曲线

```mermaid
xychart-beta
    title "HEPTANEG/Sema 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 76 --> 129
    line [80, 90, 101, 105, 113, 123, 125, 119, 116, 117, 117]
```

2026-11-26 80 → 2026-12-25 117（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `433bbe5a44ce` · [字段定义](../../DATASET.md)*
