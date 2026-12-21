# teaflask/assistant

⭐ 12 · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/teaflask/assistant) · [官网](https://docs.teaflask.com/assistant-ui) · 组织维护

**可嵌入 SaaS 产品的 AI 助手前端组件，由平台托管**

@teaflask/assistant 是 Teaflask 平台面向产品开发者提供的 AI 助手组件，以 React 组件、script 标签（web component）或 headless 入口三种形式嵌入应用，后端由 Teaflask 托管，应用保留自身业务逻辑、认证与权限。Agent 可代用户调用产品 API、连接 MCP 服务器并按 Allow/Ask/Deny 逐项授权、按预设流程执行、引导页面操作、填写表单、后台子代理处理长任务、基于产品文档回答并跨会话记忆。以 npm 包分发，需 publishable key，pre-1.0 阶段以 minor 版本承载破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- React 组件 / script 标签 / headless 三种嵌入方式
- API 与 MCP 工具按 Allow/Ask/Deny 逐项授权，动作前可在对话内审批
- 四种会话界面：角落挂件、侧边栏、⌘K 面板、整页助手
- 断线续传流式输出、崩溃后可恢复的持久运行、全程记录可审计

## 适用场景

- 在 React 应用中嵌入产品内 AI 助手
- 让助手以用户会话代为调用自有 API 并执行审批流
- 让助手基于产品文档回答用户问题并引导页面操作

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4:  An AI agent that works inside your product, in one component.
> L26: Teaflask gives your product an AI agent that understands how it works and gets things done for your users. `@teafla
> L100: npm install @teaflask/assistant

## 星数曲线

```mermaid
xychart-beta
    title "teaflask/assistant 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-04 10 → 2026-12-21 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `15faff8e3039` · [字段定义](../../DATASET.md)*
