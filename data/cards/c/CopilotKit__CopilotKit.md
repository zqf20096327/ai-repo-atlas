# CopilotKit/CopilotKit

⭐ 39,409 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CopilotKit/CopilotKit) · [官网](https://docs.copilotkit.ai) · 组织维护

**为开发者把已有 AI agent 接入前端界面的 React 等组件栈**

开源 SDK 与运行时：开发者把已构建的 agent（LangGraph、CrewAI、Mastra 等）接入 React、Angular、Vue、React Native、Slack、Teams 等前端界面，提供聊天组件、Generative UI、agent 与 UI 的共享状态、human-in-the-loop 暂停审批等能力。事件流基于其发起的 AG-UI 协议，后端 agent 逻辑无需改动。安装通过 npm/npx 完成。生产层 CopilotKit Intelligence 为云托管或自托管服务，Developer 计划免费；OpenBot for Business 为商业产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,232 位贡献者
- 涨星:近 1 天 **+24**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 397(100 个 release)
- 平台:WEB · 协议:MCP

## 能力要点

- React/Angular/Vue/React Native/Slack/Teams 多前端接入同一 agent
- AG-UI 事件流：agent 实时展示过程、读取用户视图、调用渲染 UI 的工具
- Generative UI 三种方式：注册组件、A2UI 结构化规范、沙箱 MCP Apps
- 共享状态层与 human-in-the-loop 暂停确认机制

## 适用场景

- 把已有的 LangGraph/CrewAI agent 接入 React 应用界面
- 在 Slack 或 Teams 中为已有 agent 提供对话入口
- 构建需要用户确认后执行的 agent 产品界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **CopilotKit is the open-source stack for putting AI agents in front of real users.** Bring the agent you already b
> L23: We're also the team behind **AG-UI**, the open Agent–User Interaction protocol adopted by Google, Microsoft, AWS, L
> L141: **Agent frameworks.** LangGraph · Deep Agents · CrewAI · Mastra · Google ADK · PydanticAI · Microsoft Agent Framew

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/CopilotKit 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38957 --> 39450
    line [38998, 39017, 39032, 39050, 39069, 39090, 39120, 39136, 39145, 39156, 39177, 39215, 39235, 39252, 39258, 39269, 39289, 39294, 39315, 39333, 39335, 39347, 39360, 39380, 39392, 39401, 39409]
```

2026-11-27 38,998 → 2026-12-26 39,409（+411）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c33d667c3591` · [字段定义](../../DATASET.md)*
