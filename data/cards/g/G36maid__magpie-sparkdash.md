# G36maid/magpie-sparkdash

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/G36maid/magpie-sparkdash) · 个人维护

**为 magpie 网关接入 sparkDash 管理的 DGX Spark 本地引擎插件**

面向 magpie 网关的插件 provider：读取 sparkDash 的机队遥测（模型列表、队列深度、可用性），将每台 DGX Spark 引擎注册为 `sparkdash/<model>` 模型，并按队列深度上报负载，使 magpie 的 Busy models last 排序在本地引擎排队时优先路由云端候选；引擎不可达时收回报告，按 fail-open 方式路由。通过 magpie 社区插件市场或 npm 安装，兼容 sparkDash ≥2.31 及 OpenAI 兼容引擎。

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

- 将 sparkDash 机队的每台引擎注册为 magpie 模型 provider
- 按队列深度上报负载，驱动 magpie 的 busy-last 路由
- fail-open：sparkDash 与引擎不可达时收回报告，路由不受影响
- 引擎字段直读（队列、lane、上下文长度、模型列表），dash 数据仅作回退

## 适用场景

- 多台 DGX Spark 本地推理引擎排队时自动切换云端模型
- 在 magpie 中统一接入 sparkDash 管理的本地机队
- 为本地引擎配置基于负载的路由分组

## 场景标签

 · 领域:LLM 基础设施/推理路由

## 证据(README 行号)

> L7: A magpie plugin provider fed by
> L25: that queue. magpie already has the fix — **Busy models last** — it just needs a
> L47: 3. Turn on **Busy models last** in magpie's Settings (`"busyLoad": 50` is a good default) and pick `sparkdash/<mode

## 星数曲线

```mermaid
xychart-beta
    title "G36maid/magpie-sparkdash 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5db2c26ac54a` · [字段定义](../../DATASET.md)*
