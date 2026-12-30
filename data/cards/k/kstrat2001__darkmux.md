# kstrat2001/darkmux

⭐ 13 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kstrat2001/darkmux) · [官网](https://darkmux.com) · 个人维护

**面向 Apple Silicon 的本地模型编排运行时：Mac 机群任务调度**

用 Rust 编写、经 Homebrew 分发的本地 AI 编排工具：在自有 Mac 上调度本地与托管模型的任务图，为不同角色分配不同引擎，管理统一内存中的模型加载与卸载，并提供遥测与可在桌面/手机查看的 viewer。内置 evals 基准、lab 测量与可选哈希链审计日志。代码在 macOS 沙箱中运行且需人工审阅 diff；无 Docker 依赖；单操作者定位，非多租户工具。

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

- 按角色为任务分配不同本地或托管模型的 crew 机制
- 跨多台 Mac 的机群任务分发与统一遥测视图
- 按引擎/量化/芯片对比通过率与速度的 evals
- 模型加载卸载随统一内存预算自动管理

## 适用场景

- 在自有 Mac 上让本地模型完成编码、审查等工程任务
- 通过 tailnet 把任务分发到机群中其他 Mac 并集中监控
- 测量本地模型在真实任务上的通过率与速度

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: darkmux, the AI runtime built for Apple Silicon. A mission to fix a failing test goes into darkmux, a coder writes t
> L40: |Put local models to work on your code|**darkmux** (this repo)|Missions, a crew of roles, a lab and a live view of 
> L105: - **Managed engines: LM Studio, Tensorfold and Recursive's Flint.** darkmux loads, starts, stops and budgets memor

## 星数曲线

```mermaid
xychart-beta
    title "kstrat2001/darkmux 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b5bb6692e647` · [字段定义](../../DATASET.md)*
