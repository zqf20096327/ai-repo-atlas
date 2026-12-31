# EverMind-AI/EverOS

⭐ 14,240 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护

**为 AI agent 提供共享本地 Markdown 长期记忆的存储层**

以磁盘上的 Markdown 文件为记忆源的 agent 记忆系统，存储在 ~/.everos/ 下（用户档案、episodes、SKILL.md、共享知识），由 SQLite 状态与可重建的 LanceDB 索引支撑检索。支持通过插件、MCP（uvx everos-mcp 或云端 OAuth MCP）接入 Claude Code、Codex、OpenClaw 等多种 agent，也可用 HTTP API 或 Python SDK 自托管（Python 3.12+，需一个 LLM API key，默认 OpenRouter）。提供 LoCoMo/LongMemEval 基准结果与多模态、声纹等扩展用例。Apache-2.0 许可。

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

- 以真实 .md 文件为记忆源，可用 VS Code/Obsidian/Git 编辑管理
- 支持插件、本地 MCP、云端 MCP、HTTP API 与 Python SDK 多种接入方式
- 覆盖 31 个 agent 集成（编码、个人、工作流类）
- 文本之外支持图像、PDF、音频、Office 与声纹等多模态记忆

## 适用场景

- 让 Claude Code 与 Codex 共享同一份长期项目记忆
- 为自托管 agent 搭建本地长期记忆服务
- 在 Dify 工作流中加入长期记忆能力

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS: shared, local-first Markdown memory for every AI agent
> L13:  Real Markdown files on your disk — not a database black box, not a virtual filesystem.
> L39: **Local MCP & Skill:** connect via `uvx everos-mcp` against `everos server start` (PyPI `1.8.0`), or directly to bu

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14013 --> 14260
    line [14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119, 14126, 14133, 14152, 14165, 14198, 14210, 14217, 14230, 14240]
```

2026-12-02 14,033 → 2026-12-31 14,240（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `465ce850c046` · [字段定义](../../DATASET.md)*
