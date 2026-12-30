# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端里多厂商 LLM 对话与编码 Agent 的单一 Go 二进制客户端**

以单一 Go 二进制分发的命令行 LLM 客户端：内置 15 个 provider 接入，可在终端、浏览器 UI、编辑器（ACP）、MCP 客户端、Telegram/Slack/Discord/WhatsApp、webhook、gRPC 服务器与 Kubernetes operator 等界面共享会话。核心机制包括：52 个内置工具、允许/询问/拒绝策略与影子仓库检查点的编码 agent；ReAct、Self-Refine、Chain-of-Verification、Reflexion、RAG+HyDE 与多模型交叉评审（MoA）等七种质量模式；APM 式运行时仪表盘、cron 调度器与 bot、YAML 评测套件。安全方面默认 AES-256-GCM 加密、签名发布、无遥测。文档以英文和葡萄牙语提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个内置 LLM provider，单一接口下可中途切换模型并自动故障转移
- 编码 agent 提供 52 个内置工具，动作受 allow/ask/deny 策略与检查点约束
- 七种可组合的质量模式（ReAct、Self-Refine、CoVe、Reflexion、RAG+HyDE、MoA 等）
- 跨会话记忆与上下文以 Obsidian vault 形式存储，附 LongMemEval-S 基准数据

## 适用场景

- 在终端里通过命令行与多家 LLM 交互式对话
- 让 agent 在安全策略下读写、运行和测试代码
- 把同一个 agent 接入 Telegram/Slack 等聊天渠道或 Kubernetes
- 用 YAML 评测套件对 agent 输出做回归检查

## 场景标签

`聊天机器人` `编码 Agent` `RAG` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L50: - **The same brain everywhere.** The terminal, a browser UI, editors over ACP, any MCP client, Telegram, Slack, Dis
> L100: An MCP client (stdio, SSE, HTTP with OAuth, including pre-registered clients) that reads the server configs of Cla
> L139: 15 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-12-01 94 → 2026-12-30 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6408c0866fa2` · [字段定义](../../DATASET.md)*
