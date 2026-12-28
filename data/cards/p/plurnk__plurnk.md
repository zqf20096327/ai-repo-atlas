# plurnk/plurnk

⭐ 18 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/plurnk/plurnk) · [官网](https://www.npmjs.com/package/@plurnk/plurnk) · 个人维护

**面向开发者的 Plurnk 终端客户端：CLI 与 ACPv2/MCP 接入常驻 agent 工作区**

Plurnk 是一个自托管的 agentic 运行环境：核心为 `plurnk-service` 守护进程（端口 1066），向终端、Web、Telegram bot 及对等 agent 提供持久化、不压缩的工作区，上下文由模型自行策展而非压缩。仓库本体是其终端客户端：一次性 CLI 命令与交互式 ACPv2/MCP 客户端。仓库在进入时被索引，模型可经 regex、XPath、JSONPath、全文与 tree-sitter 符号批量探索与编辑。通过标准 /acp、/mcp、/notifications 接口扩展，经 models.dev 做模型发现，provider 密钥需配置到守护进程。MIT 许可，Node.js 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 守护进程暴露持久化、不压缩的模型策展工作区
- 同时作为 ACPv2 客户端与 MCP 服务器，支持 SSE 通知流
- 支持 npm 全局安装、Linux 脚本、Homebrew、Docker Compose 与 Dev Container/GitHub Actions
- CLI 支持一次性命令与交互式会话（plurnk models、plurnk "..."）

## 适用场景

- 在终端里向本地 agent 工作区发一次性代码理解/编辑请求
- 自托管一个多客户端共享的持久 agent 会话环境
- 通过 MCP 把工作区接入编辑器或其他 agent
- 在 CI（GitHub/Forgejo Actions）流水线中运行 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > An open-standards, self-hosted agentic operating environment: a model-agnostic virtual machine daemon exposing per
> L19: Plurnk is a portable node app with a `plurnk-service` daemon that Plurnk's clients
> L97: - **MCP.** Not only does Plurnk support MCP, Plurnk is also, itself, an MCP server!

## 星数曲线

```mermaid
xychart-beta
    title "plurnk/plurnk 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 19
    line [13, 14, 15, 17, 18, 18]
```

2026-11-29 13 → 2026-12-28 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `97c575a7f056` · [字段定义](../../DATASET.md)*
