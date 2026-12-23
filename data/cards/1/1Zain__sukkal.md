# 1Zain/sukkal

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/1Zain/sukkal) · 个人维护

**团队负责人的 AI 代码审查助手：Claude Code 插件审 PR**

以 Claude Code 插件形式运行的 GitHub PR 审查工具：先输出 PR 简报（风险、工作量、阅读起点），再给出经二次 agent 核验、带 file:line 证据的少量发现，用户挑选后才以 pending review 形式发布。支持开发者自查分支、按评论生成修复提交、从回复与反馈中沉淀规则，可在 GitHub Actions 中自动运行。依赖 Claude Code、GitHub CLI 与 Python 3.9+，覆盖 macOS/Linux/Windows，仅支持 GitHub 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个发现由第二个 agent 对照代码复核并附 file:line 证据与置信度
- 扫描仓库自动生成 CLAUDE.md 与 REVIEW.md 并开 setup PR
- 从用户发布/修复/拒绝行为中学习并静音被忽略的检查
- 支持 GitHub Actions 自动模式与 ClickUp/Jira/Linear 等任务单核对

## 适用场景

- 团队负责人快速了解 PR 并挑选要发布的审查意见
- 开发者提审前自查分支并修复评审意见
- 在 CI 中对每个 PR 自动生成一条摘要评论

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Sukkal is a free, open-source **AI code review assistant** for **team leads and reviewers**, built as a
> L13: any PR fast, shows only the few findings that matter, each with `file:line` evidence, and posts nothing
> L54: - **Few, verified findings** — each check runs in parallel; a second agent re-checks every finding

## 星数曲线

```mermaid
xychart-beta
    title "1Zain/sukkal 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `035c4e0c5bbe` · [字段定义](../../DATASET.md)*
