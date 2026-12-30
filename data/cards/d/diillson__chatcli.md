# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端里的多模型 LLM 客户端：单一二进制接入 15 家提供商**

以 Go 编写、发布为单一二进制的命令行 AI 客户端，内置 15 个 LLM 提供商接口与故障回退链。核心包括 /coder 编码代理（ReAct 循环、52 个内置工具、allow/ask/deny 策略与检查点）、七种模式的质量 harness（Self-Refine、Chain-of-Verification、RAG+HyDE、Mixture-of-Agents 等）、APM 式运行时面板、长期记忆与 BM25 知识库。同一会话可通过终端、浏览器 UI、ACP 编辑器、MCP 客户端、Telegram/Slack 等聊天网关、gRPC 服务器与 Kubernetes operator 使用。Homebrew 安装，Apache-2.0 许可。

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

- 15 个内置提供商统一接口，支持会话中切换模型与自动故障回退
- /coder 代理含 52 个工具、策略门控与可回退的影子仓库检查点
- 七种可组合的质量模式：ReAct、Reflexion、RAG+HyDE、Self-Refine、Chain-of-Verification、MoA 等
- 长期记忆以 Obsidian vault 形式同步为关联笔记图，含 BM25 无密钥检索

## 适用场景

- 在终端用一条命令向不同 LLM 提问并管道化处理 git diff 等输出
- 让编码代理在自定义安全策略下读写代码、跑测试
- 通过 Telegram/Slack/Discord 网关与同一代理对话
- 在 Kubernetes 上运行 AIOps operator 监控负载并生成事后分析

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One binary for AI everywhere you work:
> L140: 15 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9938e3689995` · [字段定义](../../DATASET.md)*
