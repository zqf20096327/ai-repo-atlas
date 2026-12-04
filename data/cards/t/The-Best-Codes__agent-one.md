# The-Best-Codes/agent-one

⭐ 69 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/The-Best-Codes/agent-one) · [官网](https://www.agent-one.dev) · 个人维护

**面向终端用户的免费开源 AI 代理与深度研究桌面应用**

AgentOne 是基于 Tauri 的桌面端 AI 代理应用，支持 Windows/macOS/Linux。核心机制：通过 MCP 服务器浏览与连接 20,000+ 扩展（应用/服务/网站），支持本地 STDIO 与远程 HTTP 两种接入方式；内置 AI Model Directory 每 24 小时自动更新，开箱支持 22,000+ 模型并可添加 OpenAI 兼容供应商。提供免费方案（无需 API key）与可选账号同步；智能路由 API 为闭源。无 CLI 计划，从源码构建文档尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 20,000+ MCP 扩展浏览器与自定义 MCP 服务器支持（本地/远程）
- AI Model Directory 每 24 小时自动更新，开箱支持 22,000+ 模型
- 本地模型通过 Ollama、LM Studio、Llama 支持；BYOK 无加价
- 基于 Tauri 2 + React 19 + SQLite，数据默认本地运行

## 适用场景

- 让 AI 代理调用扩展完成从研究到产出的多步任务
- 通过 MCP 连接本地工具与服务并在聊天中渲染交互应用
- 使用自有 API key 或本地模型在桌面端运行多个并发聊天

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A free AI agent and deep-researcher.
> L59: - **Extensions & MCP:** AgentOne ships with **20,000+ built-in extensions** and supports the Model Context Protocol
> L61: - **Private by default:** Everything runs locally on your device.

## 星数曲线

```mermaid
xychart-beta
    title "The-Best-Codes/agent-one 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-04"]
    y-axis "stars" 42 --> 71
    line [44, 45, 44, 50, 51, 52, 53, 56, 58, 59, 60, 61, 64, 65, 66, 67, 68, 69, 69]
```

2026-11-01 44 → 2026-12-04 69（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9d6fd122a492` · [字段定义](../../DATASET.md)*
