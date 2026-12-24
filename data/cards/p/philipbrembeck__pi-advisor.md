# philipbrembeck/pi-advisor

⭐ 84 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**Pi 编码 agent 的第二意见顾问流插件**

面向 Pi 编码 agent 的插件：主实现由快速 Executor 模型执行，遇到重大决策、停滞或收尾审查时按需调用更聪明的 Advisor 模型给出第二意见，Advisor 只提示风险、质疑假设、建议检查项，不接管或运行工具。支持按门槛触发审查、循环检测、独立的双模型与回退配置、图像审查、成本/预算跟踪与敏感信息脱敏。通过各 harness 的原生命令安装，一个 npm 包覆盖多个 Pi 系 harness。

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

- Executor/Advisor 双模型分工，Advisor 不运行工具不接管
- 按门槛触发审查：pre-plan、重复失败、completion，含循环检测
- provider/model 白名单、一次重试回退与缓存 follow-up
- token/成本跟踪、敏感信息脱敏与图像（4 张/8MiB 上限）审查

## 适用场景

- 让便宜模型写实现、大决策时请强模型把关
- 检测 agent 重复调用工具的停滞状态
- 对实现完成前自动做一次第二意见审查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Keep implementation on a fast **Executor** model and borrow a smarter **Advisor** model only for big decisions, stal
> L11: **Works natively with Pi & Oh-my-Pi.** Also runs on Pi-based harnesses — see Supported harnesses. A Claude Code for
> L24: Requires Pi 1.0.0+ or OMP 19.0.0+.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8d7a5e0b60a7` · [字段定义](../../DATASET.md)*
