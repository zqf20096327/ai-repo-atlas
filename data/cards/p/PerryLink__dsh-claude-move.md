# PerryLink/dsh-claude-move

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 个人维护 · 中文 README

**把 Claude Code 等四源会话迁移进 DeepSeek Harness 的插件**

DeepSeek Harness 的社区插件（与官方无关），通过 /move 向导和 claude_scan/import_claude 等工具，把 Claude Code、Codex、OpenCode、Hermes 四个来源的会话 transcript、记忆、技能、CLAUDE.md 与斜杠命令读取并转换为 DSH 中可续聊的会话与上下文。源目录全程只读，写入前经审批门控，凭 move.json 台账保证幂等；支持增量重跑、大 transcript 分块流式导入、双向导出 JSONL，以及带批量导入与状态徽章的 Web 浮动面板。安装即插件挂载，无构建步骤。维护状态自 2026-10-05 起冻结。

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

- 四来源 /move 迁移向导：检测→带 diff 预览→审批门控执行→报告，幂等可重入
- 会话/记忆/技能/CLAUDE.md 全保真映射，导入后无需重启即可续聊
- 只复制不移动不删除：源文件严格只读，DSH 侧仅 create + append
- claude_export 把 DSH 会话回写成可 resume 的 Claude Code JSONL transcript

## 适用场景

- 从 Claude Code 换到 DeepSeek Harness 时带走旧项目会话与记忆
- 批量扫描并增量导入历史会话，保留原数据只读不动
- 把 Claude 技能与斜杠命令转换为 DSH 技能与命令继续使用

## 场景标签

 · 领域:AI 工具链/会话迁移

## 证据(README 行号)

> L7: 四来源迁移向导加会话导入器：只复制、不移动、不删除源文件，写入前先过审批；装一次就能把旧项目的上下文接着聊下去。
> L93: - **四来源迁移向导** —— `/move` 加 `move_detect` / `move_preview` / `move_run` 迁移 Claude Code、Codex、OpenCode 和 Hermes，审批门控且
> L30:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-claude-move>（Gitee 为镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 28 --> 39
    line [29, 30, 32, 33, 34, 35, 36, 38, 38]
```

2026-11-07 29 → 2026-12-07 38（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2e208ea36529` · [字段定义](../../DATASET.md)*
