# mgifford/accessibility-skills

⭐ 64 · JavaScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/mgifford/accessibility-skills) · [官网](https://mgifford.github.io/accessibility-skills/) · 个人维护

**面向 AI agent 的无障碍开发技能合集（40+ 主题）**

将 examples/ 目录下的无障碍最佳实践指南蒸馏为 agent 可执行的 SKILL.md 技能合集，覆盖表单、键盘、颜色对比、SVG、图表、ARIA live region 等约 30 个主题及通用技能。每个技能目录带 SYNC.md 记录规范来源与同步提交，由 sync-check.sh 引擎与 npm 脚本保持与规范文件同步；另含 evals/ 评估清单，可对模型输出做规则化打分，并含防无依据合规声明等负面护栏。通过 npx skills CLI、Claude Code、claude.ai 项目或 AGENTS.md 引用等方式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个主题技能由 examples/ 最佳实践文档蒸馏而来，附 SYNC.md 同步溯源
- npx skills CLI 安装，兼容标准 skills/ 目录布局
- npm 脚本驱动的同步检查与评估运行器（sync:diff / run:evals 等）
- 评估清单含负面护栏：拦截无依据的合规声明与残障推断

## 适用场景

- 让 AI agent 在写代码时遵循表单、键盘、颜色对比等无障碍规则
- 通过 AGENTS.md 让任意 agent 在仓库中自动加载无障碍指引
- 用评估清单检验模型输出是否做出无测试依据的合规声明

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI agent skills derived from `examples/` best practice guides.
> L4: Each skill distills a full example into agent-actionable rules.
> L79: Skills are installed into your project's local `skills/` directory so any AI agent can find them.

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/accessibility-skills 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-11"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 64]
```

2026-11-12 60 → 2026-12-11 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c19cdccebd4a` · [字段定义](../../DATASET.md)*
