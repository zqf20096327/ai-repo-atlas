# woojubb/robota

⭐ 21 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/woojubb/robota) · [官网](https://robota.io) · 个人维护

**给开发者构建 AI agent 的 TypeScript SDK 及终端编程助手**

由多个 npm 包组成的 TypeScript SDK，提供 ConversationAgent、多 provider 接入、zod 校验的函数工具调用、权限模式、生命周期 hooks、会话持久化、MCP 客户端/服务端、插件与事件系统，以及基于同一运行时的终端编程助手 CLI。要求 Node.js >=22.12，需要 API key 或 OpenAI 兼容端点；API 声明可能变更。许可为 AGPL-3.0 或商业许可双授权。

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

- 多 provider 接入（Anthropic、OpenAI、Google、DeepSeek、Qwen 等）与 FallbackProvider 故障转移
- zod 校验的函数工具与内置编程工具（shell、read、write、edit、glob、grep、web fetch）
- 权限模式、allow/ask/deny 规则与 OS 级 shell 沙箱（bubblewrap/Seatbelt）
- CLI、独立二进制安装器（SHA-256 校验）、WebRTC 设备配对与远程接管

## 适用场景

- 在 Node.js 应用中嵌入具备工具调用与权限控制的 AI agent
- 用终端 CLI 辅助编写代码
- 搭建 MCP 服务端将 agent 会话暴露为 MCP 服务器
- 多 provider 负载/故障场景下切换模型

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A composable TypeScript SDK for building AI agents, plus a terminal coding agent built on the same foundation.
> L18: Its packages provide strict types, multi-provider support, tool calling, and a plugin/event
> L170: agent-cli                              ← Product interface: terminal AI coding assistant

## 星数曲线

```mermaid
xychart-beta
    title "woojubb/robota 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a635f0561296` · [字段定义](../../DATASET.md)*
