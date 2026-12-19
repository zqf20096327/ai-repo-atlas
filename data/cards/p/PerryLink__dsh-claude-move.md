# PerryLink/dsh-claude-move

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 个人维护 · 中文 README

**把 Claude Code 等四源历史迁入 DeepSeek Harness 的插件**

以 DeepSeek Harness（DSH）插件形式提供的迁移向导与导入器：读取 ~/.claude（及 Codex、OpenCode、Hermes 数据目录）中的会话、记忆、技能与指令，转换为 DSH 中可续聊的会话并注册为 DSH 技能，另支持把 DSH 会话回导出为 Claude Code JSONL。源目录严格只读，写入前经审批门控，迁移台账（move.json）保证幂等可重入。经 dsh plugin 命令安装，纯 ESM 无构建步骤。社区插件，与 DeepSeek 官方无关。2026-10-05 起功能冻结，仅继续发兼容与缺陷修复版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /move 四来源向导：Claude Code、Codex、OpenCode、Hermes，检测→预览→审批→执行
- 源文件只读、审批门控（allowed-once 之外零写入）、move.json 台账幂等
- transcript 全保真映射为可续聊 DSH 会话，修复被中断的工具调用，超大 transcript 分块流式导入
- claude_export 双向导出为可 resume 的 Claude Code JSONL

## 适用场景

- 从 Claude Code 换到 DeepSeek Harness 时保留旧项目会话与记忆
- 批量导入多个项目的 Claude 会话并继续对话
- 把 DSH 会话导出回 Claude Code 格式备份

## 场景标签

 · 领域:开发者工具/AI 会话迁移

## 证据(README 行号)

> L29: dsh plugin --profile <name> add dsh-claude-move
> L40: Claude Code 用久了，历史都沉在、`~/.claude` 里：会话 transcript、memory、技能、`CLAUDE.md` 和 `settings.json`。`dsh-claude-move` 把这些读出来，
> L95: - **四来源迁移向导** —— `/move` 加 `move_detect` / `move_preview` / `move_run` 迁移 Claude Code、Codex、OpenCode 和 Hermes，审批门控且

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-19"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 38, 37, 37]
```

2026-11-20 33 → 2026-12-19 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f068d4f5b23c` · [字段定义](../../DATASET.md)*
