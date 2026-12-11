# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**本地优先的可视化多 Agent 构建与自动化工作台**

FLUJO 是一个本地优先的开源 AI 工作台：用户先保存模型与应用连接，再用自然语言步骤（Easy 模式）或图节点（Expert 模式）把模型、MCP 工具和其他 Agent 组合成可复用的 Agent，支持分支、循环与子流。同一套 Agent 可在聊天、定时/Webhook/文件监控等自动化触发以及 OpenAI 兼容 API、MCP 传输等外部调用中使用；内置可视化调试器、断点、工具审批与运行历史。工作区数据存于本机，自动化要求 FLUJO 服务器持续运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Easy/Expert 双模式 Agent 构建：自然语言步骤或图节点（分支/循环/子流）
- MCP 原生连接：应用市场、MCP Registry、GitHub 仓库、本地命令与工具检查器
- 自动化触发：定时 cron、Webhook、文件变更、工具轮询、网页变更、流程事件
- 可视化调试器与逐节点断点、可选工具审批、OpenAI 兼容 API 与 MCP 代理对外复用

## 适用场景

- 把多个模型与 MCP 工具编排成一个可复用的私有 Agent
- 定时或由文件/网页变更触发后台自动化任务
- 通过 OpenAI 兼容接口把已建流程接入 Cursor 等外部工具
- 调试多步 Agent 执行并逐步检查工具调用状态

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L58: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L202: Reuse FLUJO from Cline, Roo Code, Cursor, an OpenAI SDK client or another compatible MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 673 --> 679
    line [675, 676, 675, 674, 676, 677, 678, 677, 678, 678]
```

2026-11-12 675 → 2026-12-11 678（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dcf961e44738` · [字段定义](../../DATASET.md)*
