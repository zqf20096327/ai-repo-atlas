# scarletkc/agents

⭐ 232 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/scarletkc/agents) · 个人维护 · 中文 README

**面向 Claude Code/Codex CLI 等 AI 编码代理的可复用技能库**

以 SKILL.md 格式组织的技能集合，供 Claude Code、Codex CLI 及其他读取该格式的编码代理使用。技能覆盖代理间任务委派（codex-cli/devin-cli/grok-cli/antigravity-cli，含会话续接与进度检查）、写作类技能（产品文案、UX 文案、营销文案）、工程流程类技能（scoped-change 变更控界、worktree-pr 分支工作流）。安装方式包括向编码代理发送提示词、GitHub CLI 的 gh skill install 与 npx skills add，另提供 Python 脚本打包技能为 ZIP。License 为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个代理委派类技能，支持会话续接与单次权限管理
- 写作类技能（product-writing/ux-writing/marketing-copy/x-content）
- 工程流程技能：scoped-change 变更范围控制与 worktree-pr PR 工作流
- 提供 gh skill install / npx skills add 两种安装途径与 ZIP 打包脚本

## 适用场景

- 为我的 Claude Code 或 Codex CLI 挑选安装特定技能
- 让主代理把子任务委派给 Codex/Devin/Grok CLI 并跟踪进度
- 规范团队的产品文案与 UX 写作输出
- 用 worktree 技能隔离分支并准备 PR

## 场景标签

`提示工程` `编码 Agent` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: Skills for AI coding agents: Claude Code, Codex CLI, and anything else that
> L12: ## Skills

## 星数曲线

```mermaid
xychart-beta
    title "scarletkc/agents 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-07"]
    y-axis "stars" 224 --> 233
    line [225, 227, 228, 229, 230, 232, 232]
```

2026-11-07 225 → 2026-12-07 232（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c0d57acaf31` · [字段定义](../../DATASET.md)*
