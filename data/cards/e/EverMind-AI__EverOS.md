# EverMind-AI/EverOS

⭐ 14,133 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**为 AI agent 提供本地 Markdown 长期记忆的运行时**

本地优先的 agent 共享记忆运行时：将每个 agent 的长期记忆以可读的 Markdown 文件存于 ~/.everos/，用 user_id/app_id/project_id 划分作用域，本地 SQLite 与 LanceDB 自动同步，无需 MongoDB、Redis 或外部向量库；支持文本、图片、PDF、音频与 Office 文件的多模态摄入，并有后台 reflection 机制随时间精炼 profile 与 skills。以 Python 包提供本地服务器（默认端口 8000），另提供 MCP server、多款 agent 宿主插件与 EverOS Cloud。需要 Python 3.12+ 与一个 LLM API key。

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

- 记忆以纯 Markdown 文件存储，可用编辑器/Obsidian 查看并用 Git 版本管理
- 多 agent 共享记忆，按 user_id/app_id/project_id 清晰划分作用域
- 零基础设施：Markdown + SQLite + LanceDB，无需外部数据库
- 提供 MCP server、Claude Code/Codex/OpenClaw 等 10 余款宿主插件与 Cloud MCP 接入

## 适用场景

- 让 Claude Code 与 Codex 等多个 agent 共享同一份长期记忆
- 为车载座舱、智能眼镜等共享硬件设备按用户隔离记忆
- 为 Dify 工作流接入长期记忆能力

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS: shared, local-first Markdown memory for every AI agent
> L53: Every memory is stored as readable `.md` files in `~/.everos/` — inspect in your editor, browse in Obsidian, or ver
> L101: Self-host locally with **Python 3.12+** and one LLM API key (defaults to OpenRouter; supports any OpenAI-compatibl
> L198:  EverOS (this repo) Local-first, Markdown-native long-term memory runtime for agents and devices.

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13953 --> 14149
    line [13969, 13980, 14003, 14012, 14015, 14019, 14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119, 14126, 14133]
```

2026-11-24 13,969 → 2026-12-23 14,133（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7d686efe3d9c` · [字段定义](../../DATASET.md)*
