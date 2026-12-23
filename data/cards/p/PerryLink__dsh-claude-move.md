# PerryLink/dsh-claude-move

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-claude-move) · [官网](https://www.npmjs.com/package/dsh-claude-move) · 组织维护 · 中文 README

**将四个 AI 代理的历史会话批量迁移进 DeepSeek Harness 的插件**

运行在 DeepSeek Harness（DSH）中的 DSH 插件，从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理扫描并导入历史会话、记忆片段、技能定义与项目指令，导入后的会话可作为原生 DSH 会话续聊。通过 /move 向导执行，遵循只读复制、显式审批（requireApproval 默认 true）与 move.json 幂等账本三项原则，不修改源目录。通过 dsh plugin 命令安装，要求 DSH 0.3.x 与 Node >=24.9.0；自 2026-10-05 功能冻结，2026-12-20 起进入 180 天日落窗口，后续能力收拢至 dsh-session-sync。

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

- 四源统一探测与导入：Claude Code、Codex、OpenCode、Hermes 的会话、记忆与技能
- 只读复制 + 显式审批 + move.json 幂等账本，支持重跑不重复导入
- 导入会话可通过 /resume-claude 接续上下文继续开发
- 提供斜杠命令、代理可调用工具与 Web 浮动迁移面板三种入口

## 适用场景

- 从 Claude Code 等代理切换到 DeepSeek Harness 时搬运历史会话与记忆
- 多仓库协作场景按项目隔离导入 CLAUDE.md 与会话资产
- 重复运行迁移向导做增量导入，或导出归档快照

## 场景标签

 · 领域:开发者工具/AI 代理生态

## 证据(README 行号)

> L17: `dsh-claude-move` 是运行在 DeepSeek Harness（DSH）中的迁移插件，支持从 Claude Code、Codex、OpenCode 与 Hermes 四个本地代理来源扫描并导入历史会话记录、记忆片段
> L19: 插件默认遵循只读复制（copy-only）、显式审批（`requireApproval: true`）与幂等账本（`move.json`）三项安全原则：不会修改或删除源代理的本地目录，也不会自动覆盖 DSH 的运行配置，适合在切换
> L26: dsh plugin --profile web add dsh-claude-move

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-claude-move 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-23"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 38, 37, 37]
```

2026-11-24 34 → 2026-12-23 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2e9fd4343e1c` · [字段定义](../../DATASET.md)*
