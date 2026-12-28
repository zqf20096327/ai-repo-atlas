# woojubb/robota

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/woojubb/robota) · [官网](https://robota.io) · 个人维护

**给开发者构建 AI agent 的 TypeScript SDK 与终端编码助手**

由多个 npm 包组成的 TypeScript SDK：提供严格类型、多模型供应商接入、工具调用（zod 校验）、权限模式与生命周期钩子、会话持久化、MCP 双向连接及插件/事件架构；同一套库之上构建了终端编码 agent（CLI），支持 sandbox、后台 daemon、多设备会话与 WebRTC 远程协作。要求 Node.js >=22.12.0，采用 AGPL-3.0 或商业许可双授权，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商接入与 FallbackProvider 故障转移（Anthropic/OpenAI/Gemini/DeepSeek/Qwen 等）
- zod 校验的函数工具与内置编码工具（shell/read/write/edit/glob/grep/web fetch）
- 权限模式、allow/ask/deny 规则与 OS 级 shell sandbox（bubblewrap/Seatbelt）
- MCP 双向：可作为 MCP 客户端，也可将自身会话作为 MCP server 提供服务

## 适用场景

- 在 Node.js 应用中嵌入带工具调用与权限控制的 AI agent
- 在终端使用 CLI 编码助手并配置 fallback 模型
- 将多个 agent 与人组织进共享的圆桌对话
- 为多设备间的会话交接与远程共驾搭建通道

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A composable TypeScript SDK for building AI agents, plus a terminal coding agent built on the same foundation.
> L18: Its packages provide strict types, multi-provider support, tool calling, and a plugin/event
> L178: Every package below is published on npm under `@robota-sdk/` and has its own version. An SDK package

## 星数曲线

```mermaid
xychart-beta
    title "woojubb/robota 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-29 21 → 2026-12-28 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c3b054c09bd4` · [字段定义](../../DATASET.md)*
