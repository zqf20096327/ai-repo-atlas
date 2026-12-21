# cacheplane/threadplane

⭐ 166 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**为 React/Angular 应用接入 LangGraph 与 AG-UI agent 的聊天 UI 库**

开源的前端组件库，为 React 19 与 Angular 20–22 应用提供 AI 聊天界面：流式回复、工具调用展示、人工审批（interrupts/resume）、持久化线程切换与生成式 UI（受控组件注册表渲染）。通过 @threadplane/langgraph 与 @threadplane/ag-ui 适配器连接后端，所有后端统一实现 @threadplane/core 的 AgentSession 契约；无需账号或云服务，提供无后端的 fake agent 用于开发与测试。以 npm 包分发，全部 MIT 许可。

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

- 统一 AgentSession 契约，LangGraph 与 AG-UI 适配器可互换且组件不变
- Angular Signals 绑定消息/状态/工具调用/interrupts，无需订阅或 async pipe
- 受控注册表的生成式 UI，agent 只能渲染注册组件
- 提供无后端、无 LLM 的 fake agent 会话用于开发与测试

## 适用场景

- 在 React/Angular 应用中嵌入 agent 聊天界面并接 LangGraph 后端
- 需要人工审批/中断恢复环节的 agent 交互流程
- 在自有设计系统内渲染 agent 生成的 UI 组件
- 在后端就绪前先用 fake agent 开发与测试聊天界面

## 场景标签

 · 领域:AI 应用开发/前端基础设施

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L31: in your Angular or React app. Connect LangGraph or AG-UI to resume threads stored by
> L183: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 163 --> 167
    line [165, 164, 165, 166, 165, 166, 166]
```

2026-11-22 165 → 2026-12-21 166（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d989d328799e` · [字段定义](../../DATASET.md)*
