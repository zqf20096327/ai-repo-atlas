# philipbrembeck/pi-advisor

⭐ 75 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**为 Pi 编码代理提供双模型顾问-执行者审查流程的插件**

作为 Pi 编码代理的插件，将执行模型与顾问模型分离：执行者负责写代码，顾问在关键决策、停滞尝试和最终审查时通过 ask_advisor 工具或自动审查门提供第二意见（风险、替代方案、验证步骤），但不运行工具、不接管工作。提供循环检测、模型白名单、token/成本核算、隐私脱敏、图像审查与可选 fallback 模型等配置，经 /advisor-settings 等命令管理。要求 Pi 1.0.0+，经 npm 或 GitHub 安装。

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

- ask_advisor 工具与自动审查门（计划前、失败后、完成前）提供第二意见
- 循环检测评估重复工具调用，输出 proceed/revise/blocked 决定
- 执行者与顾问独立的模型与推理配置，同模型调用默认跳过
- 按响应的 token 与成本核算，纳入 Pi 的 /cost 汇总

## 适用场景

- 日常实现用快速模型，关键决策时调用前沿模型复核
- 代理反复失败时自动触发审查并决定继续或回退
- 完成前让顾问模型对改动做最终验证性审查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A configurable second-opinion workflow for Pi coding agents, inspired by the "Steering Black-Box LLMs with Advisor M
> L9: `pi-advisor-flow` keeps one model focused on execution and makes a second, smarter model available for consequential
> L44: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "philipbrembeck/pi-advisor 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 52 --> 77
    line [58, 59, 54, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75]
```

2026-11-01 58 → 2026-12-04 75（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c62a0c025688` · [字段定义](../../DATASET.md)*
