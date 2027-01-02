# olimorris/agentsdk.nvim

⭐ 21 · Lua · MIT · 推送 2026-12-28 · [GitHub](https://github.com/olimorris/agentsdk.nvim) · [官网](https://agentsdk.olimorris.dev) · 个人维护

**给 Neovim 插件开发者连接 LLM 与 agent 的 SDK**

AgentSDK.nvim 是一个 Lua SDK，供开发者在 Neovim 插件中通过 HTTP 和 ACP 协议连接 LLM 与 agent。SDK 承担流式输出、会话历史、凭证管理、MCP、工具调用与权限请求转发等部分，开发者只需编写 Neovim 侧插件代码，官方示例以 61-175 行的单文件 Lua 实现网页摘要、代码解释、拼写修复、聊天等功能。要求 Neovim 0.13 及以上，当前处于 beta，Lua 函数在 1.0 前可能变更。项目源自 CodeCompanion.nvim 的适配器代码。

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

- 通过 HTTP 与 ACP 一套 API 连接 LLM 与 agent
- 多插件共享同一组适配器与 API key
- 提供流式输出、会话历史、MCP、工具调用与权限请求转发
- 测试模式下无需网络或 API key

## 适用场景

- 在 Neovim 插件中接入 LLM 实现网页摘要或代码解释
- 构建带工具调用与权限确认的编辑器 AI 插件
- 在无网络、无 API key 环境下测试插件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSDK.nvim. The SDK for connecting Neovim plugins to LLMs and agents, over HTTP and ACP
> L3: Build a Neovim plugin that talks to LLMs and agents in under 100 lines of Lua.
> L5: AgentSDK.nvim connects your plugin to LLMs and agents, over HTTP and ACP. It handles streaming, history, credentials

## 星数曲线

```mermaid
xychart-beta
    title "olimorris/agentsdk.nvim 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 22
    line [3, 16, 15, 17, 18, 21, 21]
```

2026-12-23 3 → 2027-01-02 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `34635a150166` · [字段定义](../../DATASET.md)*
