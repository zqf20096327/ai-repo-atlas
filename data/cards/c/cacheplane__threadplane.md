# cacheplane/threadplane

⭐ 167 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cacheplane/threadplane) · [官网](https://threadplane.ai) · 组织维护

**面向 agent 的 Angular/React 聊天 UI 库：线程、审批与生成式 UI**

开源 TypeScript 前端库，为 agent 应用提供聊天界面：流式回复、工具调用展示、持久化线程、人工审批（interrupts）与生成式 UI 组件注册。基于统一的 AgentSession 契约（@threadplane/core），通过适配器接入 LangGraph 或 AG-UI 后端，组件层与后端解耦，可切换适配器而不改组件代码。提供无后端的 fake agent 供开发与测试，Angular 侧以 Signals 暴露会话状态。npm 分发，MIT 许可，无需账号或云服务。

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

- 统一 AgentSession 契约，LangGraph 与 AG-UI 适配器可互换
- 流式回复、工具调用展示、持久化线程与人工审批（interrupts/resume）
- 生成式 UI 经组件注册表渲染，agent 只能使用开发者注册的组件
- Angular Signals 会话状态绑定，无 zone.js 依赖；提供内存 fake agent 支持测试

## 适用场景

- 在 React 或 Angular 应用中嵌入与 LangGraph agent 交互的聊天界面
- 实现 agent 人工审批流程与中断恢复
- 为 agent 输出注册自定义组件实现生成式 UI
- 无后端先行开发与测试聊天界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Open-source Angular and React AI chat UI for LangGraph and AG-UI.
> L32: Threadplane streams replies, displays tool calls and collects human approvals
> L186: Every backend speaks one contract: the `AgentSession` in `@threadplane/core`.

## 星数曲线

```mermaid
xychart-beta
    title "cacheplane/threadplane 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 164 --> 168
    line [165, 166, 165, 166, 167, 167]
```

2026-12-04 165 → 2027-01-02 167（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cc931d845973` · [字段定义](../../DATASET.md)*
