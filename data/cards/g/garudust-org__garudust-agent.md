# garudust-org/garudust-agent

⭐ 33 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/garudust-org/garudust-agent) · [官网](https://garudust-org.github.io/garudust-agent/) · 组织维护 · 中文 README

**Rust 自托管 AI agent 运行时：持久记忆、技能沉淀、多平台接入**

以 Rust 编写的开源 AI agent 运行时，单个约 10 MB 静态二进制，无运行时依赖。提供三种运行形态：egui 桌面工作台、终端 CLI、无头守护进程（REST+WebSocket，接入 Telegram/Discord/Slack/Matrix/LINE/WhatsApp 等 7 个聊天平台）。内置持久记忆与工作流沉淀为技能脚本、混合 RAG 文档摄取（向量+SQLite FTS5）、MCP 兼容、沙箱执行与审批门控、密钥脱敏。需配置 LLM provider API key 方可使用，支持 Rust 1.87+ 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制三种运行形态：桌面应用、CLI TUI、无头守护进程
- 内置 24 个 LLM provider 配置，含密钥自动轮换
- 持久记忆目录与多步工作流自动沉淀为可复用技能脚本
- 7 个聊天平台适配器，按用户会话隔离与 RBAC

## 适用场景

- 在自有服务器/VPS 上自托管个人 AI agent
- 把 agent 通过 Telegram/Discord 等聊天平台提供给多用户使用
- 摄取本地 PDF/Markdown 文档做检索增强问答
- 在树莓派等低资源设备上运行常驻 agent

## 场景标签

`RAG` `Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L19:  A lightweight (~10 MB), self-improving AI agent runtime built in Rust with zero runtime dependencies.
> L103: - 🔀 **24+ LLM Providers Supported** — Seamlessly switch between Anthropic, OpenAI, Gemini, Groq, Mistral, DeepSeek
> L104: - ⚡ **Parallel Tool Dispatch & MCP** — Built-in web search, browser automation (CDP), terminal execution, file sys

## 星数曲线

```mermaid
xychart-beta
    title "garudust-org/garudust-agent 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-21"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 33, 33]
```

2026-11-22 31 → 2026-12-21 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a8880505932f` · [字段定义](../../DATASET.md)*
