# cacheplane/threadplane

⭐ 167 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**面向 Agent 前端的 Angular/React 聊天 UI 库，接 LangGraph 与 AG-UI**

开源的前端聊天 UI 库，为 Angular 20–22 与 React 19 应用提供流式回复、工具调用展示、人工审批（interrupts/resume）、持久线程切换与 generative UI 渲染。核心是框架中立的 AgentSession 契约，LangGraph 与 AG-UI 各有适配包，组件与后端解耦、可互换；另提供内存 fake agent 用于无后端开发与测试。以 npm 多包（均 MIT）发布，无需账号或云服务。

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

- AgentSession 契约统一 LangGraph 与 AG-UI 后端，组件可互换
- Angular Signals 直接绑定消息/状态/工具调用，无需订阅
- generative UI 经注册表白名单渲染，限制在设计系统内
- 内存 fake agent 支持无后端、无 API key 的开发与测试

## 适用场景

- 给自有 Agent 后端加一套 Angular 或 React 聊天界面
- 在 Agent 对话中收集人工审批并恢复运行
- 用注册组件把 Agent 输出渲染成受控的业务 UI

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L32: Threadplane streams replies, displays tool calls and collects human approvals
> L33: in your Angular or React app. Connect LangGraph or AG-UI to resume threads stored by

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-28", "2027-01-01"]
    y-axis "stars" 164 --> 168
    line [165, 166, 165, 166, 167, 167]
```

2026-12-03 165 → 2027-01-01 167（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1b5b9d407cce` · [字段定义](../../DATASET.md)*
