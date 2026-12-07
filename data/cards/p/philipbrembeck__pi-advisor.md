# philipbrembeck/pi-advisor

⭐ 78 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**给 Pi 编码代理提供第二意见顾问工作流的插件**

pi-advisor-flow 是 Pi Coding Agent 的扩展插件：让一个模型专注执行，并在关键决策、停滞或收尾审查时调用第二个模型给出风险、备选方案与验证建议，但不接管工作或运行工具。提供按需咨询工具、可配置审查门、循环检测、双模型独立配置与回退、用量核算、隐私脱敏等机制。需 Pi 1.0.0+，通过 npm/GitHub 安装。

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

- ask_advisor 按需第二意见与配置化审查门（计划前、失败后、完成前）
- Executor 与 Advisor 模型独立配置，支持回退模型与模型白名单
- 循环检测可基于失败策略停止工具动作或会话
- 令牌/成本核算与 /advisor-stats 结果采纳统计

## 适用场景

- 编码任务中在关键决策处获得第二模型审查
- 检测并阻断重复失败的工具调用循环
- 按需控制会话历史与代码上下文向顾问模型的披露范围

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: `pi-advisor-flow` keeps one model focused on execution and makes a second, smarter model available for consequential
> L44: ## Install
> L46: Requires Pi 1.0.0+ (1.x).

## 星数曲线

```mermaid
xychart-beta
    title "philipbrembeck/pi-advisor 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 52 --> 80
    line [54, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 77, 78]
```

2026-11-07 54 → 2026-12-07 78（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1ebab9d10994` · [字段定义](../../DATASET.md)*
