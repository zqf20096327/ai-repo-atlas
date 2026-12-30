# EverMind-AI/EverOS

⭐ 14,230 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**给 AI agent 共享的本地优先 Markdown 长期记忆运行时**

本地优先的 agent 长期记忆运行时：把记忆以真实 .md 文件存储在 ~/.everos/ 下，按 user_id/app_id/project_id 分层，包含用户画像、事件记录、可复用 SKILL.md 与共享知识；无需外部数据库服务，内置嵌入式 SQLite 与 LanceDB 做检索索引。以 Python 包提供（pip install everos），启动本地 MCP 服务器（Streamable HTTP），并通过插件、SDK 与 Cloud MCP 接入 31 个 agent 宿主（Claude Code、Codex、Cursor、OpenClaw、Dify 等），支持多模态输入（图片、PDF、音频、Office）。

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

- 记忆以真实 .md 文件落盘，可用 Git/Obsidian/VS Code 查看编辑
- 本地 MCP 服务器（everos server start）与零安装 Cloud MCP 两种接入方式
- 11 个官方宿主插件与覆盖 31 个本地宿主的 EverMe CLI
- 多模态输入支持（图片/PDF/音频/Office，含声纹识别参考栈）

## 适用场景

- 让 Claude Code 记住我在 Codex 里做过的决策
- 多个 agent 共享同一份本地长期记忆与用户偏好
- 在声纹会议室、智能座舱、眼镜等边缘设备上做按人记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS: shared, local-first Markdown memory for every AI agent
> L57: EverOS stores persisted memory as **real `.md` files in `~/.everos/`** — inspect in VS Code, browse in Obsidian, ve
> L115: Self-host locally with **Python 3.12+** and one LLM API key (defaults to OpenRouter; supports any OpenAI-compatibl

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 14007 --> 14250
    line [14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119, 14126, 14133, 14152, 14165, 14198, 14210, 14217, 14230]
```

2026-12-01 14,027 → 2026-12-30 14,230（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ac44343451ce` · [字段定义](../../DATASET.md)*
