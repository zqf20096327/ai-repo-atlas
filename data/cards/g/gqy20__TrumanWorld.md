# gqy20/TrumanWorld

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gqy20/TrumanWorld) · [官网](https://home.gqy20.top/projects/trumanworld/) · 个人维护 · 中文 README

**AI 小镇社会模拟系统：观察不知自己是 AI 的居民**

面向实验与观测的 AI 社会模拟平台：用户作为导演创建世界、注入事件、观察 AI 居民的记忆与互动，其中主角 Truman 不知自己是 AI，会逐渐产生怀疑并寻找真相。后端基于 FastAPI，提供 run 生命周期、自动 tick 调度、规则治理与经济状态；前端为 Next.js 导演控制台，含世界视图、时间线、事件回放；另提供 truman CLI 通过 API 操作世界。Agent 认知层借鉴 Generative Agents 的记忆流、反思与规划架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导演只能观察和注入事件，不能操控居民想法的设计约束
- 借鉴 Generative Agents 的记忆流、反思、规划三组件架构
- 规则治理与最小经济状态（cash、就业、住房等）已落地后端
- 提供 truman CLI 与 FastAPI 后端，浏览器与命令行统一操作入口

## 适用场景

- 观察 AI 社会中的涌现行为与社交动态
- 研究 AI agent 产品的形态边界
- 为创意工作生成故事情节与角色关系

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个面向实验与观测的 AI 社会模拟系统。在这个小镇里，AI 居民们自然地生活、工作、社交。
> L49: - **Generative Agents** — 斯坦福大学开创性研究，首次展示 AI 能在虚拟小镇中自然生活、社交。提出了三个核心组件：记忆流（Memory Stream）、反思（Reflection）、规划（Plan）。本项

## 星数曲线

```mermaid
xychart-beta
    title "gqy20/TrumanWorld 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1c8e71e108db` · [字段定义](../../DATASET.md)*
