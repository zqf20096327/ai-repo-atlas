# cacheplane/threadplane

⭐ 166 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**面向前端开发者的 Angular/React AI 聊天 UI 与线程状态库**

Threadplane 是一组 TypeScript npm 包，为 Angular 20–22 与 React 19 应用提供 agent 聊天界面组件与会话状态层：流式回复、工具调用展示、人工审批/interrupts、持久线程、子代理状态与生成式 UI。后端通过适配器接入 LangGraph 或任何 AG-UI 兼容端点，统一到框架中立的 AgentSession 契约；无后端时可用内置 fake agent 在浏览器中确定性测试。组件通过 Angular Signals 暴露消息、状态、线程切换等接口，生成式 UI 经开发者注册的组件渲染。MIT 许可，无需账号或云服务。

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

- 统一 AgentSession 契约：换后端只改 createSession 工厂，组件与模板不变
- 流式回复、工具调用、人工审批 interrupts、持久线程与子代理展示
- 生成式 UI 经 provideViews 注册表渲染，限定在自有设计系统内
- 内置 fake agent 与 MockAgentTransport，无需 API key 即可开发与测试

## 适用场景

- 在 Angular/React 应用中嵌入与 LangGraph agent 对话的聊天界面
- 接入 AG-UI 兼容后端并复用同一套聊天组件
- 在无后端、无 LLM 的情况下先构建和测试聊天 UI
- 在前端展示工具调用进度、人工审批与生成式 UI 组件

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L30: Threadplane streams replies, displays tool calls and collects human approvals
> L184: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 162 --> 188
    line [186, 169, 165, 164, 165, 166, 165, 166]
```

2026-11-19 186 → 2026-12-18 166（-20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1e85ea5f6e56` · [字段定义](../../DATASET.md)*
