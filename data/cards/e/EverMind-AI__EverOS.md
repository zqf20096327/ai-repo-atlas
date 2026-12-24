# EverMind-AI/EverOS

⭐ 14,165 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**给 AI agent 提供共享、本地优先的 Markdown 长期记忆**

EverOS 是一个供多个 AI agent 共享的本地长期记忆运行时：将持久化记忆以真实 .md 文件存放在 ~/.everos/，可用 VS Code/Obsidian/Git 直接查看编辑，无 Postgres/MongoDB/Redis 等外部数据库服务器；记忆按 user_id/app_id/project_id 分层，区分用户偏好、SKILL.md 技能与共享知识，内置 SQLite 与 LanceDB 做检索。通过插件或 MCP 服务器接入 Claude Code、Codex、OpenClaw 等 31 个本地 host，也提供零安装的 Cloud MCP 端点。自托管需 Python 3.12+ 和一个 LLM API key。README 列出 LoCoMo/LongMemEval 等基准数值。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 19,9 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 安装:pypi 包 `everos` 月下载 20,408
- 平台:— · 协议:MCP

## 能力要点

- 记忆以真实 .md 文件存储于 ~/.everos/，可用 Git/Obsidian 管理并可重建派生索引
- 提供 MCP 服务器（uvx everos-mcp）及 11 个 host 插件，覆盖 31 个本地 agent
- 支持多模态输入（图像、PDF、音频、Office 文档）与边缘硬件共享场景
- 本地模式零外部基础设施（文件 + 内嵌 SQLite 与 LanceDB）

## 适用场景

- 让多个 agent（如 Claude Code 与 Codex）共享同一份长期记忆
- 给智能座舱、声纹会议室、机器人等共享设备加跨会话记忆
- 本地自托管一套可审计、可版本化的 agent 记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS: shared, local-first Markdown memory for every AI agent
> L54: Most memory tools trap what your agents know inside a vector store, a Postgres database, or a virtual filesystem be
> L114: Self-host locally with **Python 3.12+** and one LLM API key (defaults to OpenRouter; supports any OpenAI-compatibl

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13963 --> 14169
    line [13980, 14003, 14012, 14015, 14019, 14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119, 14126, 14133, 14152]
```

2026-11-25 13,980 → 2026-12-24 14,152（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4b80f0c1b041` · [字段定义](../../DATASET.md)*
