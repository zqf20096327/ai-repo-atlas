# jjlien06/ai-memory-oss

⭐ 8 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jjlien06/ai-memory-oss) · 个人维护

**给多个编码助手共享本地记忆与指令的工具**

本地运行的跨助手记忆层：把决策存为 Markdown（core.md 与 topics/*.md），用 SQLite FTS5 做混合检索，召回结果附带文件、日期引用与打开原文的命令；可将统一的指令块发布到 Claude Code、Codex、Gemini、Hermes 等助手的配置文件，仅管理标记块并自动备份原文件。支持项目隔离、--replaces 修正、undo/restore、forget 确认删除，人工审核蒸馏建议。默认离线，仅用 Python 标准库，可选接入模型；支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite FTS5 本地混合检索，召回带引用与打开原文命令
- 向 Claude Code/Codex/Gemini/Hermes 等发布统一指令块，仅管理标记块并备份
- 项目隔离、历史版本（每文件 30 版）、undo/forget 需确认的编辑控制
- 默认离线运行，无模型、无账户、无后台服务

## 适用场景

- 让 Claude Code 与 Codex 共用同一套项目决策记录
- 从过去的会话记录中检索此前做过的决定
- 团队内统一各编码助手的基础指令

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Keep one set of instructions for your coding assistants. Save decisions in Markdown, search past conversations local
> L108: |Assistant|Published instructions|Searchable local data|
> L119: - **Your files are the source of truth.** Edit `core.md` and `topics/*.md` with any editor. A different store can 

## 星数曲线

```mermaid
xychart-beta
    title "jjlien06/ai-memory-oss 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1fcc6d146451` · [字段定义](../../DATASET.md)*
