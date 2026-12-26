# woojubb/robota

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/woojubb/robota) · [官网](https://robota.io) · 个人维护

**构建 AI Agent 的 TypeScript SDK 及终端编程助手**

由多个 npm 包组成的可组合 TypeScript SDK，用于构建 AI agent：提供严格类型、多 provider 接入、zod 校验的工具调用、权限模式与生命周期钩子、插件/事件架构、会话持久化与 MCP 双向连接。同一套库之上组装出终端编程助手 agent-cli，可通过 npx 运行或全局 npm 安装，也提供 macOS/Linux/Windows 独立二进制安装脚本。要求 Node.js >=22.12.0。API 可能变动，升级需查阅 CHANGELOG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 接入：Anthropic、OpenAI、Google Gemini、DeepSeek、Qwen、Gemma、OpenRouter 及任意 OpenAI 兼容端点，含 FallbackProvider 故障转移
- zod 校验的函数工具与内置编码工具（shell/read/write/edit/glob/grep/web fetch）
- 权限模式、allow/ask/deny 规则、生命周期钩子与 OS 级 shell 沙箱（bubblewrap/Seatbelt）
- MCP 双向：可连 MCP 服务器，也可将 Robota 会话作为 MCP 服务器提供

## 适用场景

- 用 TypeScript 在自己的应用中嵌入带工具调用的 agent
- 在终端使用编程助手进行代码编辑与检索
- 为多模型配置故障转移降级策略
- 通过 MCP 协议接入或对外提供 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A composable TypeScript SDK for building AI agents, plus a terminal coding agent built on the same foundation.
> L18: Its packages provide strict types, multi-provider support, tool calling, and a plugin/event
> L19: architecture. The terminal agent uses the same neutral building blocks you can embed in your own

## 星数曲线

```mermaid
xychart-beta
    title "woojubb/robota 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `585776163893` · [字段定义](../../DATASET.md)*
