# philipbrembeck/pi-advisor

⭐ 83 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**为 Pi 编码智能体提供可配置的第二意见顾问工作流插件**

pi-advisor-flow 是 Pi Coding Agent 的扩展插件，将执行模型与顾问模型分离：执行者负责写代码，顾问在关键决策、循环卡死与完成前审查时提供风险评估、替代方案和验证步骤，但不接管工作、不运行工具。机制包括 ask_advisor 工具、可配置审查门、循环检测、模型白名单、token/成本核算与隐私控制（密钥脱敏、上下文披露上限）。需 Pi 1.0.0+，通过 pi install 或 npm 安装。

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

- ask_advisor 按需征询 + 计划前/重复失败后/完成前的自动审查门
- 重复工具调用循环检测，输出 proceed/revise/blocked 决定
- 执行者与顾问独立的模型与推理控制，同模型征询默认跳过
- 按响应的 token 与成本核算，并计入 Pi /cost

## 适用场景

- 让快速模型干活、仅在关键决策时借用更强模型
- 为智能体卡死或反复失败的情况加入自动拦截审查
- 完成前对代码改动做独立复核

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: `pi-advisor-flow` keeps one model focused on execution and makes a second, smarter model available for consequential
> L44: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "philipbrembeck/pi-advisor 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 67 --> 84
    line [68, 69, 70, 71, 72, 73, 74, 75, 77, 78, 79, 78, 79, 80, 81, 82, 83, 83]
```

2026-11-21 68 → 2026-12-20 83（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1da591299c00` · [字段定义](../../DATASET.md)*
