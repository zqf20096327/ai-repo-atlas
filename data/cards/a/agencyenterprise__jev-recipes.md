# agencyenterprise/jev-recipes

⭐ 38 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/agencyenterprise/jev-recipes) · [官网](https://jev-recipes.com) · 组织维护

**JS/TS 文本决策配方库：248 个带置信度的路由/重排/门控函数**

面向 JavaScript 和 TypeScript 应用，将文本小判断（路由、重排、证据核验、工具调用门控等）封装为 248 个单一函数（recipe），每个函数调用 TypeSafe AI 的 Jev 决策模型，对候选答案赋概率，按置信阈值返回 status: 'ready' 或 'review' 的类型化结果。需 Node.js 22.23.4+、ES modules 与 TypeSafe API key；提供 npx CLI 可无 key 查看保存的演示与结果，支持 Vercel AI SDK 与 LangChain.js 适配模块及批量调用。README 提醒置信分不保证正确，需在自己的数据上测量阈值。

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

- 248 个单一职责配方：route/rerank/verify/tool-call-gate/completion-gate 等
- ready/review 两态结果与置信阈值策略，不确定时转人工
- npx CLI 支持 demo/list/describe/run，部分命令无需 API key
- 提供 Vercel AI SDK 与 LangChain.js 适配模块（需自行安装 ai 或 @langchain/core）

## 适用场景

- 客服系统自动分派工单到合适团队
- agent 循环中审核工具调用是否放行
- RAG 流程中挑选最相关段落并核验证据充分性

## 场景标签

 · 领域:LLM 基础设施/决策组件

## 证据(README 行号)

> L18: jev-recipes packages each of these judgments as a **recipe**: a single JavaScript function with a defined input, a 
> L209: The `jev-recipes/ai-sdk` and `jev-recipes/langchain` modules connect recipes to agents built with the Vercel AI SD

## 星数曲线

```mermaid
xychart-beta
    title "agencyenterprise/jev-recipes 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-27 37 → 2026-12-26 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3245c1845707` · [字段定义](../../DATASET.md)*
