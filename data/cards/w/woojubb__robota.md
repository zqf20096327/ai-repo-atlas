# woojubb/robota

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/woojubb/robota) · [官网](https://robota.io) · 个人维护

**TypeScript AI Agent 框架：多提供商接入、工具调用与 CLI 编程助手**

面向开发者的 TypeScript SDK 套件，用于构建 AI Agent：agent-core 提供 ConversationAgent（run/runStream、历史、工具调用、结构化输出），agent-provider 按厂商子路径接入 Anthropic/OpenAI/Gemini/DeepSeek/Qwen 等，agent-tools 提供 zod 校验的函数工具与内置编码工具，agent-framework 提供 createQuery、会话、权限模式与钩子。自带终端 CLI 编程助手与桌面应用，通过 npm 分发多个包。许可证为 AGPL-3.0 或商业许可，API 可能变化。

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

- 多提供商接入与 FallbackProvider 故障转移（CLI 暴露 --fallback-model）
- zod 运行时校验的函数工具与内置编码工具（shell/read/write/edit/glob/grep/web fetch）
- 权限模式、allow/ask/deny 规则、生命周期钩子与 OS 级沙箱（bubblewrap/Seatbelt）
- MCP 双向支持：连接 MCP 服务器，也可将 Robota 会话作为 MCP 服务器提供

## 适用场景

- 在自己的 Node.js 应用中嵌入可调用工具的 AI Agent
- 在终端用 CLI 助手操作代码库
- 通过 OpenAI 兼容 baseURL 接入自建或本地模型服务
- 为 Agent 运行添加权限控制、遥测与插件

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Robota — An adaptable foundation for AI agents
> L39: To add an agent to your app, start with the SDK.
> L190: agent-cli                              ← Product interface: terminal AI coding assistant

## 星数曲线

```mermaid
xychart-beta
    title "woojubb/robota 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-02 21 → 2026-12-31 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ffff251cc8e6` · [字段定义](../../DATASET.md)*
