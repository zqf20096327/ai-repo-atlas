# jagreehal/ai-sdk-guardrails

⭐ 25 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jagreehal/ai-sdk-guardrails) · [官网](https://www.npmjs.com/package/ai-sdk-guardrails) · 个人维护

**Vercel AI SDK 中间件：拦截提示与响应做安全与成本控制**

面向 Vercel AI SDK 的中间件库（monorepo 结构，核心包发布至 npm），通过拦截提示词和响应为 AI 应用添加输入/输出安全控制、质量控制与成本管理。提供 62 个可运行示例覆盖各类 guardrail 模式与用法，附文档站点。开发要求 Node.js 22+ 与 pnpm 10+，使用 changesets 管理发布。适合在 Vercel AI SDK 技术栈上构建应用的开发者。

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

- 以中间件形式拦截 AI SDK 的提示与响应
- 提供安全控制、质量控制与成本管理三类能力
- 附带 62 个可运行示例
- 核心包发布至 npm，附文档站点

## 适用场景

- 为基于 Vercel AI SDK 的应用添加输入/输出安全检查
- 在生成链路中做质量控制与成本管理
- 参考示例学习 guardrail 的各种模式

## 场景标签

 · 领域:LLM 基础设施/中间件

## 证据(README 行号)

> L3: A monorepo for AI SDK Guardrails - input and output safety controls for the Vercel AI SDK.
> L42: - **ai-sdk-guardrails** - The core library providing guardrails middleware for the Vercel AI SDK

## 星数曲线

```mermaid
xychart-beta
    title "jagreehal/ai-sdk-guardrails 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9bb7a071df51` · [字段定义](../../DATASET.md)*
