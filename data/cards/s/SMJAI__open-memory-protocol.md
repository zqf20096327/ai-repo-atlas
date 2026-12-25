# SMJAI/open-memory-protocol

⭐ 89 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/SMJAI/open-memory-protocol) · 个人维护

**跨工具可移植的 AI 记忆开放协议及参考服务器**

OMP 是关于 AI 工具如何存储、检索与共享用户记忆的厂商中立规范，包含内存对象模式（情景/语义/程序性三类）、REST API（CRUD 与语义搜索）、认证与可移植的导出/导入格式。项目同时提供可自托管的参考服务器（Node.js 22+，支持 npx 与 Docker 一键运行）、官方托管实例、浏览器扩展（OMP Bridge）与 CLI。通过 MCP 适配器接入 Claude Desktop/Claude Code，通过注入 .cursorrules、copilot-instructions、AGENTS.md 等方式接入 Cursor、Copilot、Codex CLI，并支持跨工具会话交接。服务器可配置 Anthropic 或 OpenAI key 启用记忆抽取与压缩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规范+参考服务器+适配器的完整组合，自托管一行 Docker 命令即可运行
- 提供公开托管服务器与移动端 PWA，无需安装即可试用
- 适配器覆盖 Claude (MCP)、Cursor、GitHub Copilot、Codex CLI 及任意 AI CLI
- 记忆导出/导入采用可移植 JSON 格式，支持跨服务器迁移

## 适用场景

- 让 Claude 与自建 agent 共享同一份用户记忆
- 在 ChatGPT 与 Claude Code 之间自动交接对话上下文
- 自托管记忆服务器，避免记忆数据留在厂商数据库中

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L33: **Open Memory Protocol** is a vendor-neutral specification for how AI tools store, retrieve, and share memory about
> L37: - **A reference server** — self-hostable, open-source, runs in Docker in one command
> L39: - **A set of adapters** — plug-ins for Claude (MCP), OpenAI, Cursor, and more

## 星数曲线

```mermaid
xychart-beta
    title "SMJAI/open-memory-protocol 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-18", "2026-12-25"]
    y-axis "stars" 86 --> 90
    line [87, 88, 89, 89]
```

2026-11-26 87 → 2026-12-25 89（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8ba7c7601ac4` · [字段定义](../../DATASET.md)*
