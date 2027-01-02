# ramonw18/llama-stack

⭐ 585 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ramonw18/llama-stack) · [官网](https://ramonw18.github.io/llama-stack/) · 个人维护

**面向 ML 工程师的本地/托管推理统一 API 层**

Llama Stack 定位为运行开源模型推理与 agent 的统一 API 层，提供 provider 抽象（一个客户端 API 按请求切换本地或托管模型）、tool calling 支持与 eval 工作流，并附 Windows 10/11 安装脚本与参考页面。README 以一位独立 ML 工程师的使用访谈形式描述日常工作流：从 Windows 脚本搭建、stack config 中定义 providers、调试工具调用循环，到用固定 prompt 集跑 eval 比较不同 provider 得分。声明为独立撰写的参考页，MIT 许可，providers 与集成可能随版本变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- provider 抽象：客户端对接单一 API，按请求切换本地/托管模型
- tool calling 支持，可记录每次工具调用日志
- eval 工作流：固定 prompt 集跨 provider 比较得分
- 提供 Windows 10/11 setup 脚本与在线参考页

## 适用场景

- 在 Windows 上为小型语言模型应用搭建统一推理 API
- 在不改动应用代码的情况下切换或替换 provider
- 用 eval runner 对比不同 provider 的模型表现再交付

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Llama Stack, unified provider API, open model inference, agent workflows, Windows setup
> L20: The user is an independent ML engineer who builds internal tooling for small language model apps. They have run Lla
> L26: Most mornings start with a quick check that the inference endpoint is up, then I spend the day switching between pr

## 星数曲线

```mermaid
xychart-beta
    title "ramonw18/llama-stack 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 638
    line [49, 185, 259, 372, 436, 507, 568, 585, 585]
```

2026-12-24 49 → 2027-01-02 585（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `558b3d52c678` · [字段定义](../../DATASET.md)*
