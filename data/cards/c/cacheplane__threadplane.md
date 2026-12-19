# cacheplane/threadplane

⭐ 166 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**为 React/Angular 应用提供 agent 聊天界面的开源组件库**

基于 TypeScript 的 Angular 与 React 组件库，提供 agent 聊天界面所需的前端能力：流式回复、工具调用展示、人工审批中断、持久化线程、子 agent 流与生成式 UI。通过 LangGraph 与 AG-UI 两种适配器接入后端，所有后端统一到框架中立的 AgentSession 契约，组件层不感知后端类型，可互换适配器。MIT 许可、无账号无云依赖，支持无后端的 fake agent 先行构建与测试。以 npm 多包形式发布。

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

- Angular Signals 驱动的 injectAgent() 统一接口，覆盖消息、中断、子 agent、线程切换等能力
- LangGraph 与 AG-UI 双适配器，组件层可互换后端
- 注册表控制的可控生成式 UI 渲染
- 提供无后端的 fake agent 用于构建与测试

## 适用场景

- 在 React/Angular 应用中嵌入 agent 聊天界面
- 展示工具调用进度并实现人工审批中断流程
- 接入 LangGraph 或 AG-UI 后端并保持线程持久化

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L31: in your Angular or React app. Connect LangGraph or AG-UI to resume threads stored by
> L183: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 163 --> 170
    line [169, 165, 164, 165, 166, 165, 166, 166]
```

2026-11-20 169 → 2026-12-19 166（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b59497a15df1` · [字段定义](../../DATASET.md)*
