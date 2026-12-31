# PerryLink/dsh-claude-move

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 组织维护 · 中文 README

**DSH 插件：将四款代理历史会话安全导入 DSH 可续聊会话**

运行在 DeepSeek Harness（DSH）中的迁移插件，从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源扫描并导入历史会话、记忆片段、技能定义与项目指令，转换为可续聊的原生 DSH 会话。遵循只读复制、显式审批（requireApproval 默认 true）与 move.json 幂等账本三项安全原则，不修改源代理目录。提供斜杠命令、代理工具与 Web 浮动面板三种入口。自 2026-10-05 进入功能冻结，2026-12-20 起进入 180 天日落窗口，后续能力收拢至 dsh-session-sync。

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

- 四源统一探测导入：Claude Code、Codex、OpenCode 与 Hermes 的会话、记忆与技能
- 只读复制+显式审批+幂等账本（move.json）的安全迁移机制
- 导入后 /resume-claude 可接续上下文继续开发
- 斜杠命令、代理工具（move_detect/move_preview 等）与 Web 浮动面板三入口

## 适用场景

- 从 Claude Code 切换到 DSH 时批量迁移历史会话与记忆
- 多仓库协作中按项目隔离导入历史资产
- 迁移前预览审批待导入项，避免覆盖或误导入

## 场景标签

 · 领域:开发者工具/会话迁移

## 证据(README 行号)

> L7: **面向 DeepSeek Harness 的四源一站式只读迁移向导——将 Claude Code、Codex、OpenCode 与 Hermes 的历史会话、记忆与技能安全导入为可续聊的 DSH 会话。**
> L21: `dsh-claude-move` 是运行在 DeepSeek Harness（DSH）中的迁移插件，支持从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源扫描并导入历史会话记录、记忆片段
> L9: > 维护与日落窗口说明：`dsh-claude-move` 自 `2026-10-05` 起进入功能冻结期，并于 `2026-12-20` 至 `2027-06-18`（180 天迁移窗口）处于定期日落阶段（Timed-Sunset

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-28", "2026-12-31"]
    y-axis "stars" 35 --> 39
    line [36, 38, 37, 38, 38]
```

2026-12-01 36 → 2026-12-31 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b9941d3d2b4b` · [字段定义](../../DATASET.md)*
