# philipbrembeck/pi-advisor

⭐ 84 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**为 Pi 编码 Agent 提供第二意见审查的插件**

面向 Pi 编码 Agent 的插件，实现 Advisor/Executor 双模型流程：执行模型负责具体实现，仅在重大决策、多次失败或完成审查时调用顾问模型获取第二意见；Advisor 只标记风险、质疑假设、建议检查项，不运行工具、不接管任务。提供按需与门控审查（pre-plan、重复失败、完成）、工具调用循环检测、独立模型配置与回退、图像审查、隐私上下文控制及成本统计。通过各宿主的原生包管理器安装，要求 Pi 1.0.0+ 或 OMP 19.0.0+。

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

- 按需与门控的 Advisor 审查（pre-plan、repeated failures、completion 三类门控）
- 重复工具调用的自动循环检测（proceed/revise/blocked）
- Executor 与 Advisor 独立模型配置、provider/model 白名单与单次回退
- 隐私控制：秘密脱敏、图像上限（4 张、8 MiB）、成本与预算追踪

## 适用场景

- 让低成本模型执行编码任务、关键节点用更强模型复核
- 排查 Agent 陷入重复工具调用的僵局
- 控制 Agent 会话的上下文披露范围与 token 成本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A second-opinion workflow for Pi coding agents, inspired by "Steering Black-Box LLMs with Advisor Models" and Claude
> L9: Keep implementation on a fast **Executor** model and borrow a smarter **Advisor** model only for big decisions, stal

## 星数曲线

```mermaid
xychart-beta
    title "philipbrembeck/pi-advisor 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 68 --> 85
    line [69, 70, 71, 72, 73, 74, 75, 77, 78, 79, 78, 79, 80, 81, 82, 83, 84, 84]
```

2026-11-25 69 → 2026-12-24 84（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5888a7405788` · [字段定义](../../DATASET.md)*
