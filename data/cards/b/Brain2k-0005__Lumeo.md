# Brain2k-0005/Lumeo

⭐ 27 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Brain2k-0005/Lumeo) · [官网](https://lumeo.nativ.sh/) · 组织维护

**给 .NET Blazor 开发者的 shadcn 风格 UI 组件库**

面向 Blazor WASM 与 Server 应用的组件库：提供 196 个组件，覆盖布局、表单、数据表格、图表（ECharts 后端）、调度器、甘特图、流程画布等类别，含 14 种语言本地化、RTL、8 套主题与暗色模式。AI 相关部分为 PromptInput、StreamingText、AgentMessageList 等 UI 组件原语，以及供 LLM 代码生成读取组件 schema 的 MCP server 和 Agent Skill 安装包。通过 NuGet 安装，或用 CLI 将组件源码拷贝进自有仓库定制；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 196 个可访问组件，支持 Blazor WASM 与 Server
- AI 组件原语：PromptInput、StreamingText、AgentMessageList、ToolCallCard、ReasoningDisplay
- MCP server 提供 13 个工具（组件 schema、示例、markup 校验等）供 LLM 代码生成使用
- shadcn 式 CLI（lumeo add/eject）可将组件源码拷贝进自有仓库

## 适用场景

- 为 Blazor 企业应用搭建表单、表格、图表等界面
- 构建带流式输出与 Agent 消息列表的 AI 聊天界面
- 配置 MCP server 让 AI 编码工具生成正确的 Lumeo 标记

## 场景标签

 · 领域:软件开发/UI 组件库

## 证据(README 行号)

> L3: **196 accessible Blazor components, AI-ready, motion-integrated, shadcn-inspired.**
> L34: - **AI primitives** — `PromptInput`, `StreamingText`, `AgentMessageList`, `ToolCallCard`, `ReasoningDisplay`
> L124: Give Claude, ChatGPT, Copilot, or Cursor the schemas + examples they need to write correct Lumeo markup. 13 tools:

## 星数曲线

```mermaid
xychart-beta
    title "Brain2k-0005/Lumeo 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-26 24 → 2026-12-25 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `719fa00812ee` · [字段定义](../../DATASET.md)*
