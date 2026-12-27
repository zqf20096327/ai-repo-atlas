# olimorris/agentsdk.nvim

⭐ 17 · Lua · MIT · 推送 2026-12-25 · [GitHub](https://github.com/olimorris/agentsdk.nvim) · [官网](https://agentsdk.olimorris.dev) · 个人维护

**为 Neovim 插件连接 LLM 与 agent 提供 SDK**

面向 Neovim 插件开发者的 Lua SDK：通过 HTTP 与 ACP 将插件接入 LLM 与 agent，统一处理流式输出、会话历史、凭据管理与 MCP，插件作者只需实现 Neovim 侧逻辑。提供单文件示例（网页摘要、代码解释、拼写修复、缓冲区聊天等），支持无网络与 API key 的插件测试。要求 Neovim 0.13 及以上，当前处于 beta，1.0 前 Lua 函数可能变更。文档另册提供安装与适配器配置说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过一套 API 经 HTTP 与 ACP 连接 LLM 与 agent
- 跨插件共享适配器与 API key
- 流式回复写入 handler，保留会话历史
- 无需网络或 API key 的插件测试

## 适用场景

- 用不到 100 行 Lua 构建自己的 AI Neovim 插件
- 为插件接入多个 LLM 适配器并统一管理凭据
- 基于 CodeCompanion 之外的方案自建 AI 插件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSDK.nvim. The SDK for connecting Neovim plugins to LLMs and agents, over HTTP and ACP
> L5: AgentSDK.nvim connects your plugin to LLMs and agents, over HTTP and ACP. It handles streaming, history, credentials
> L32: To use AI in Neovim today, install CodeCompanion.nvim. AgentSDK is for building your own plugin. It started from Co

## 星数曲线

```mermaid
xychart-beta
    title "olimorris/agentsdk.nvim 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 16, 15, 17]
```

2026-12-23 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `be1b52b27ddd` · [字段定义](../../DATASET.md)*
