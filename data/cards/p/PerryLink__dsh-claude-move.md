# PerryLink/dsh-claude-move

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 个人维护 · 中文 README

**面向 DSH 用户的四来源会话迁移插件：把 Claude Code 等旧上下文导入续聊**

DeepSeek Harness（DSH）的社区插件，通过 /move 向导与 claude_scan/import_claude 等工具，把 Claude Code、Codex、OpenCode、Hermes 的会话 transcript、记忆、技能、CLAUDE.md 与斜杠命令读取并转换为 DSH 中可续聊的会话与上下文。源目录全程只读，写入前经审批门控（allowed-once），以 move.json 台账保证幂等；支持增量重跑、双向导出与零构建 Web 面板。2026-10-05 起功能冻结，仅发兼容与缺陷修复版本，未退役。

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

- 四来源（Claude Code/Codex/OpenCode/Hermes）迁移向导，检测→预览→审批→执行
- 会话全保真映射（user/assistant/tool/thinking），修复被中断的工具调用，可增量续导
- 记忆注入为实时提示词段落，技能注册为真正的 DSH 技能，命令迁移后从 move.json 重建
- claude_export 可把 DSH 会话回写成可 resume 的 Claude Code JSONL transcript

## 适用场景

- 把长期使用 Claude Code 积累的会话、记忆和技能迁到 DSH 继续聊
- 团队从多个编码 agent 工具统一收敛到 DSH 工作流
- 需要双向导出，保留可回到 Claude Code 的 transcript 副本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: 四来源迁移向导加会话导入器：只复制、不移动、不删除源文件，写入前先过审批；装一次就能把旧项目的上下文接着聊下去。
> L95: - **四来源迁移向导** —— `/move` 加 `move_detect` / `move_preview` / `move_run` 迁移 Claude Code、Codex、OpenCode 和 Hermes，审批门控且
> L298: - **仅公开服务**——`sessionPersistence` / `workspaceRegistry` / `tools` / `commands` / `systemPrompt` / `skills` / `webS

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-20"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 38, 37, 37]
```

2026-11-21 33 → 2026-12-20 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `03b64b466b06` · [字段定义](../../DATASET.md)*
