# PerryLink/dsh-claude-move

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 个人维护 · 中文 README

**把 Claude Code 等四个工具的历史迁入 DeepSeek Harness 的插件**

面向 DeepSeek Harness（DSH）的社区插件，通过 /move 向导与 /claude-import-all 等命令，将 Claude Code、Codex、OpenCode、Hermes 的会话 transcript、记忆、技能、CLAUDE.md 与斜杠命令只读读取并转换为可续聊的 DSH 会话与上下文。写入前经审批门控（allowed-once），以 move.json 台账保证幂等；另支持把 DSH 会话回写为 Claude JSONL、Web 浮动迁移面板。2026-10-05 起功能冻结，仍发兼容与缺陷修复版本。经 dsh plugin add 安装，无构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四来源（Claude Code/Codex/OpenCode/Hermes）只读迁移向导，审批门控且幂等
- 全保真导入 transcript 为可续聊 DSH 会话，记忆与 CLAUDE.md 注入为实时提示词段落
- claude_export 双向导出：DSH 会话回写为可 resume 的 Claude Code JSONL
- Web 浮动迁移面板，带批量导入进度与状态徽章

## 适用场景

- 从 Claude Code 换到 DeepSeek Harness 时继续旧项目会话
- 批量迁移多个项目的记忆、技能与斜杠命令
- 把 DSH 会话导出回 Claude Code 格式备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: 四来源迁移向导加会话导入器：只复制、不移动、不删除源文件，写入前先过审批；装一次就能把旧项目的上下文接着聊下去。
> L29: dsh plugin --profile <name> add dsh-claude-move
> L95: - **四来源迁移向导** —— `/move` 加 `move_detect` / `move_preview` / `move_run` 迁移 Claude Code、Codex、OpenCode 和 Hermes，审批门控且

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-22"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 38, 37, 37]
```

2026-11-23 34 → 2026-12-22 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9be0fa228cac` · [字段定义](../../DATASET.md)*
