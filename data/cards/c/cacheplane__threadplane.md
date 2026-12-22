# cacheplane/threadplane

⭐ 166 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**给 React/Angular 开发者的 agent 聊天 UI 组件库**

面向 Angular 与 React 的开源 AI 聊天界面组件库，围绕 LangGraph 与 AG-UI 后端适配器构建，支持流式回复、工具调用展示、人工审批、持久化线程与注册自定义组件的生成式 UI。核心是框架中立的 AgentSession 契约，UI 组件只依赖该契约，可在 LangGraph 与 AG-UI 后端之间切换而不改动组件。提供无后端的 fake agent 用于在无服务器、无 API key 时构建与测试 UI，全部包以 MIT 许可发布。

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

- AgentSession 统一契约，UI 组件与后端类型解耦，可切换 LangGraph/AG-UI 适配器
- 支持流式回复、工具调用进度、中断/人工审批、子代理与线程切换
- 生成式 UI 通过开发者控制的组件注册表渲染，仅限白名单组件
- 提供 fake agent 与 MockAgentTransport，支持无后端开发与测试

## 适用场景

- 在 React/Angular 应用中为 LangGraph agent 搭建聊天界面
- 实现带人工审批的 human-in-the-loop 工作流
- 在无后端阶段先行开发与测试聊天 UI
- 用自定义组件渲染 agent 输出的生成式界面

## 场景标签

 · 领域:AI 应用开发框架/UI 组件库

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L32: Threadplane streams replies, displays tool calls and collects human approvals
> L185: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 163 --> 167
    line [164, 165, 166, 165, 166, 166]
```

2026-11-23 164 → 2026-12-22 166（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2f4f736e6a71` · [字段定义](../../DATASET.md)*
