# BuXiuDN/dsh-forge

⭐ 3 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/BuXiuDN/dsh-forge) · 个人维护 · 中文 README

**DSH 插件：把需求拆成阶段计划并由子代理执行**

为 DeepSeek Harness 开发的第三方插件，通过 /forge 命令将需求拆分为阶段计划与子任务，用户在确认卡上编辑阶段、依赖与验收项后，由子代理按计划执行；支持逐阶段选择模型、依赖满足的阶段并行执行、进度查看与小结返工。通过 DSH 桌面端插件管理器安装，配置含并行数、阶段上限、重试预算与模型预设等选项。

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

- 需求拆解为阶段计划，用户确认后子代理按计划执行
- 逐阶段模型选择与省钱/均衡/质量三档预设路由
- 依赖满足的阶段可并行执行，重叠写入排队
- /forge status 与 /forge doctor 提供进度与就绪诊断

## 适用场景

- 先定位改动点、再实现、再按清单验收的分步开发工作
- 多个可并行阶段需要跟踪进度的任务
- 对交付做补测或按阶段返工的重复执行场景

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: DSH Forge — An independent plugin for DeepSeek Harness with editable stage plans, per-stage model selection, paralle
> L14: - **能分步骤验收的工作**：例如先定位改动点，再实现，再按清单验证。确认卡能编辑阶段标题、指令和验收项，按依赖勾选阶段，或为各阶段选模型。
> L44: |`/forge <需求>`|开启 Forge，并提交本轮需求|

## 星数曲线

```mermaid
xychart-beta
    title "BuXiuDN/dsh-forge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f07fba8cd739` · [字段定义](../../DATASET.md)*
