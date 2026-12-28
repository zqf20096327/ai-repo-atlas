# maelstrom-co/maelstrom

⭐ 17 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/maelstrom-co/maelstrom) · [官网](https://maelstrom-ai.co) · 组织维护

**意图驱动应用的 React 框架：语音/文本意图编排 UI 组件**

Maelstrom 是用于构建意图驱动应用的开源框架：用户通过语音或文本表达意图，模型在开发者预定义的组件（Vessel，含 Variants、Actions、尺寸约束的类型化状态机）之上选择、排布与调用，而非生成界面内容。引擎为无状态 LLM 决策核心，返回布局树与动作；客户端按序应用并通过尺寸观察者闭环。提供 React 绑定、框架无关 client、可选 DevTools 与语音模块（需单独配置）。MIT 许可，提供 React starter 与 BYOK 在线 demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只在预定义 Vessel 间选择/排布/调用，不生成组件内容
- 默认 tiling 模式（H/V 分裂树）与 grid 模式（整数网格）两种离散布局
- 引擎无状态，zod schema 在运行时校验消息契约
- 语音为可选模块，与 UI 规划边界分离

## 适用场景

- 用语音或自然语言驱动应用界面布局与操作
- 在既有 React 应用中接入意图驱动的组件编排
- 让模型在开发者约束内组合真实业务组件完成任务

## 场景标签

 · 领域:前端开发框架/生成式 UI

## 证据(README 行号)

> L9: **Maelstrom is an open-source framework for building intent-driven apps.**
> L171: Maelstrom's specific focus is **AI-directed spatial layout over your pre-built,
> L185: |`@maelstrom-co/engine`|The LLM decision core, built on TanStack AI|

## 星数曲线

```mermaid
xychart-beta
    title "maelstrom-co/maelstrom 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-28"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0150c8d0ce06` · [字段定义](../../DATASET.md)*
