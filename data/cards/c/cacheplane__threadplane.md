# cacheplane/threadplane

⭐ 166 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**给前端开发者的 Angular/React agent 聊天 UI 库**

面向 Angular 20–22 与 React 19 的开源 AI 聊天界面组件库：流式回复、工具调用展示、人工审批（interrupts/resume）、持久化线程与生成式 UI。核心机制是框架中立的 AgentSession 契约（@threadplane/core），通过 LangGraph 与 AG-UI 两个适配器对接后端，injectAgent() 把会话状态暴露为 Angular Signals；提供 provideFakeAgent() 无后端模拟与测试路径。npm 发布多包，MIT 许可，声明无账号、无云端。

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

- 框架中立 AgentSession 契约，LangGraph 与 AG-UI 双适配器可互换
- injectAgent() 以 Angular Signals 暴露消息、工具调用、中断、线程切换等能力
- 生成式 UI 经自控注册表渲染，限定在设计系统组件内
- provideFakeAgent() 支持无后端、无 API key 的确定性模拟与测试

## 适用场景

- 在 React 或 Angular 应用里嵌入与 LangGraph agent 交互的聊天界面
- 为 agent 对话流接入人工审批与中断恢复环节
- 用自建组件实现 agent 驱动的生成式 UI
- 在后端就绪前用模拟会话先行开发与测试聊天 UI

## 场景标签

 · 领域:AI 应用开发/前端 UI 框架

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L31: in your Angular or React app. Connect LangGraph or AG-UI to resume threads stored by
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9f4977c09985` · [字段定义](../../DATASET.md)*
