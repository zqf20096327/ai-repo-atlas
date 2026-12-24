# mario-andreschak/FLUJO

⭐ 677 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**可视化构建私有 AI Agent 的工作台：编排流程、工具与自动化**

本地优先的开源 AI 工作区，以 Node.js+React 运行，可下载桌面安装包、脚本安装或 npx 运行。用户保存模型与应用连接后，用自然语言步骤或图式节点构建可复用 Agent，支持分支、循环、子流程与逐步调试（断点、状态查看、工具调用审批）。通过 MCP 协议接入文件、浏览器等外部工具；提供定时/Webhook/文件变更等触发方式的自动化、多 Agent 会议与 Persona 等实验功能，并暴露 OpenAI 兼容 API 供外部客户端调用已建流程。工作区数据存于本机，云端模型按所发请求处理。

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

- Easy/Expert 双模式 Agent 构建：自然语言步骤或图式节点编排
- MCP 原生接入：从注册表、GitHub 仓库或本地命令连接工具服务器并可检查
- 可视化调试器：断点、逐步执行、工具调用审批
- 多种自动化触发（cron、webhook、文件、工具轮询、页面变更）

## 适用场景

- 本地搭建私人 AI Agent 并接入自有工具与 API
- 定时或事件触发地自动运行 Agent 流程
- 将已构建流程通过 OpenAI 兼容接口嵌入其他软件

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L60: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L204: Reuse FLUJO from Cline, Roo Code, Cursor, an OpenAI SDK client or another compatible MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 673 --> 680
    line [674, 676, 677, 678, 677, 678, 679, 678, 677, 677]
```

2026-11-25 674 → 2026-12-24 677（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd626027efac` · [字段定义](../../DATASET.md)*
