# cacheplane/threadplane

⭐ 167 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**给 React/Angular 开发者提供的 agent 聊天 UI 库，接入 LangGraph 与 AG-UI**

开源的 Angular 与 React AI 聊天 UI 组件库（MIT 许可），支持流式回复、工具调用展示、人工审批中断、持久化线程切换与生成式 UI。通过统一的 AgentSession 契约对接 LangGraph 与 AG-UI 两类后端，以 @threadplane/angular、react、core 等 npm 包分发；提供无后端的 fake agent 用于测试与先行构建 UI，生成式 UI 组件经注册表白名单渲染。要求 Angular 20–22 或 React 19。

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

- React 与 Angular 双框架聊天 UI，同一 AgentSession 契约适配 LangGraph 与 AG-UI 后端
- 支持流式回复、工具调用展示、人工审批中断与子 agent 流
- 生成式 UI 经组件注册表渲染，限制在应用自身设计系统内
- 提供 fake agent 内存会话用于无后端开发与组件测试

## 适用场景

- 给已有 LangGraph 后端的 agent 应用加聊天界面
- 在 AG-UI 协议后端上构建流式对话前端
- 实现人工审批的中断-恢复交互流程

## 场景标签

 · 领域:agent 应用前端/开发框架

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L33: in your Angular or React app. Connect LangGraph or AG-UI to resume threads stored by
> L186: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-30"]
    y-axis "stars" 164 --> 168
    line [165, 166, 165, 166, 167, 167]
```

2026-12-01 165 → 2026-12-30 167（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e8596075b2df` · [字段定义](../../DATASET.md)*
