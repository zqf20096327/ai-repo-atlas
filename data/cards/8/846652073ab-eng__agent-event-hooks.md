# 846652073ab-eng/agent-event-hooks

⭐ 93 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/846652073ab-eng/agent-event-hooks) · [官网](https://846652073ab-eng.github.io/agent-event-hooks/) · 组织维护 · 中文 README

**给 AI agent 运行时加装钩子层与护栏的中间件库**

面向 AI agent 运行时的通用事件中间件：提供七个生命周期事件（系统提示装配、流式输出、工具调用前后等）的注册表与洋葱规则链，用 YAML 声明 event+when+action，不改宿主源码。支持改写上下文注入、延迟触发（按轮次/时间）、工具派发前的执行边界硬闸（路径/网络/操作数），可选 fold.js 流过滤器检测并折叠模型拒答。Node ≥20、零依赖、ESM，经宿主适配映射表接入不同 agent 宿主。源自嘉兴大学。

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

- 七个生命周期事件 + 洋葱中间件，YAML 声明式规则链
- tools/pre-execute 执行边界硬闸：路径/网络/操作数派发前 deny
- fold.js 拒答折叠过滤器（73 条真值集 F1 0.933）
- 宿主适配仅需事件名映射表，规则链/fold/deferred 均为纯函数

## 适用场景

- 给 agent 的工具调用加执行边界（限路径、禁公网出口、限操作次数）
- 按轮次或时间点向模型上下文注入契约文本
- 检测并折叠历史中的模型拒答轮，避免后续轮被牵制
- 观测 agent 全链路事件并逐事件统计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L42: 给 AI agent 运行时用的通用钩子层：**七个生命周期事件 + 洋葱中间件 + 配置驱动规则**，另带一个可选的拒答折叠流过滤器。
> L44: > 宿主没有名叫 "hook system" 的 API。真身是事件中间件：`ctx.on(event, handler)`，handler 拿到事件参数与 `next()`。agent-event-hooks 把这层包成注册表 
> L146: - 宿主侧接口只有两处：`ctx.on(event, handler)` 与 `ctx.provide/tools.register`。换宿主时改这两处即可，规则链与 fold 都是纯函数。

## 星数曲线

```mermaid
xychart-beta
    title "846652073ab-eng/agent-event-hooks 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 101
    line [6, 66, 83, 88, 90, 93, 93]
```

2026-12-04 6 → 2026-12-11 93（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7d8dfb20e6df` · [字段定义](../../DATASET.md)*
