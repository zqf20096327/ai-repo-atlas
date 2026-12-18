# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**可视化构建私有 AI 代理的工作台：编排工作流、MCP 与自动化**

本地优先的开源 AI 工作空间：将模型连接与 MCP 应用保存后，用自然语言步骤或图式节点（分支、循环、子流、handoff）构建可复用的多代理工作流，并提供 Talk 聊天界面、可视化调试器、工具调用审批与定时/Webhook/文件监听等自动化触发。工作区数据存于本机，云端模型按请求发送。提供 Windows 安装包、PowerShell/Shell 安装脚本、npx 运行方式与 Docker/源码构建等安装途径。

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

- Easy/Expert 两种模式构建代理，支持分支、循环与子流编排
- MCP 原生连接：从 Registry、GitHub 仓库或本地命令接入工具并可检视
- 可视化调试器：断点、逐步执行、状态检视与上下文窗口计量
- 通过 OpenAI 兼容 API 与 MCP 传输在外部客户端中复用流程

## 适用场景

- 把模型、工具和子代理组合成带分支与循环的自动化工作流
- 通过 MCP 给代理接入文件、浏览器和外部服务
- 按计划或文件变更自动运行已保存的代理流程
- 在 Cursor 等 MCP 客户端中以工具形式调用本地流程

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: FLUJO is an open-source, local-first AI workspace. Save your model and app connections once, build reusable agents 
> L58: - **Choose your provider:** OpenAI, Azure OpenAI, Anthropic, Google Gemini, X.ai, OpenRouter, supported subscriptio
> L70: Give agents access to files, browsers, APIs and other services through the **Model Context Protocol**.

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 673 --> 680
    line [675, 676, 675, 674, 676, 677, 678, 677, 678, 679, 678, 678]
```

2026-11-19 675 → 2026-12-18 678（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30331e9e8466` · [字段定义](../../DATASET.md)*
