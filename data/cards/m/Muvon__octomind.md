# Muvon/octomind

⭐ 685 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 组织维护

**省 token 的开源终端 AI 编码 agent，可接入任意模型与 MCP 工具**

运行在终端、CI 或 daemon 的开源 AI 编码 agent（Apache 2.0）：读取并编辑代码、执行命令与测试。核心机制包括上下文压缩（旧消息替换为摘要、可按块原样恢复）、以 TOML 文件定义的 guardrails（guards/hooks/validators，不依赖模型判定）、以及默认附带的闭源插件 Besydr（免费，负责完成度检查与经验学习，可关闭）。支持 ChatGPT 订阅、各家 API key、Octomind hub 付费服务或本地模型服务。提供 curl 安装脚本、Homebrew、Cargo 等安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文压缩：摘要替换旧消息，recall 工具可原样恢复原文块
- TOML 文件式 guardrails（guards/hooks/validators），规则不经过模型
- 五种运行面：交互 CLI、非交互 CI、daemon、WebSocket 服务、ACP（Zed/JetBrains/VS Code/Neovim）
- MCP 客户端支持 stdio 与 Streamable HTTP，含 OAuth

## 适用场景

- 在终端让 agent 读代码、改代码并运行测试修复 bug
- 在 CI 或定时任务中以非交互方式运行编码 agent
- 在 IDE（Zed/JetBrains/VS Code/Neovim）中通过 ACP 接入 agent
- 用自己的 ChatGPT 订阅或本地模型驱动编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The open-source AI coding agent that burns fewer tokens.
> L42: Use it with your ChatGPT plan, an API key from OpenAI, Anthropic, OpenRouter, DeepSeek or another provider, or a mo
> L77: You're now in a session with the `developer` agent. Type what you want done. It reads your code and runs commands w

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 656 --> 687
    line [660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677, 679, 681, 682, 685, 685]
```

2026-12-02 660 → 2026-12-31 685（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `759bcbbb6e13` · [字段定义](../../DATASET.md)*
