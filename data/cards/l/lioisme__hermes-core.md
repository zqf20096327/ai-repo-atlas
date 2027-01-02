# lioisme/hermes-core

⭐ 6 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/lioisme/hermes-core) · [官网](https://hermesrouter.org) · 个人维护

**为 AI 网关开发者提供 Rust 可复用基础设施库**

由 14 个 crate 组成的 Rust 工作区，为构建 AI/token 网关的应用提供可复用组件：路由算法（候选排序、重试、容量与健康判定）、驱动契约、OpenAI/Anthropic/Gemini 协议适配与转换、模型元数据解析、整数计价运算与用量统计。以编译期集成为定位，本身不运行网关服务，不绑定特定数据库、身份系统或商业策略；候选数据、HTTP 客户端、持久化与授权由使用方应用提供。固定 Rust 1.96.0 工具链，采用 AGPL-3.0-only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个能力 crate 覆盖路由、计价、用量、协议适配与驱动契约
- 提供 OpenAI Chat Completions/Responses、Anthropic Messages、Gemini generateContent 协议适配器
- 整数计价运算与 token 计量，编译期集成，不要求特定数据库或身份系统
- hermes-core-kit 作为统一再导出门面 crate

## 适用场景

- 构建自己的 AI 网关或代理服务时复用路由与计价组件
- 在 Rust 项目中转换 OpenAI/Anthropic/Gemini 三方协议请求
- 实现 token 计量与整数运算的用量结算逻辑

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Reusable Rust infrastructure for AI and token gateways: routing algorithms, driver
> L26: |`hermes-core-drivers`|Driver and authorization contracts, canonical wire types, transport policy and SSE parsing|

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-core 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-20 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c11d7c938b89` · [字段定义](../../DATASET.md)*
