# mgifford/accessibility-skills

⭐ 70 · JavaScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/mgifford/accessibility-skills) · [官网](https://mgifford.github.io/accessibility-skills/) · 个人维护

**面向 AI agent 的无障碍开发技能合集：30+ 主题规则**

将 examples/ 中的无障碍最佳实践指南提炼为 agent 可执行的 SKILL.md 规则合集，覆盖表单、键盘、色彩对比、ARIA、图表、SVG 等 30+ 主题。可通过 npx skills CLI、Claude Code 本地打包、claude.ai 项目指令、AGENTS.md 或 Cursor/Copilot 配置多种方式安装使用。配套 sync 工作流（SYNC.md 记录来源与审查状态）与 evals 评估清单（确定性断言，不调用模型）。examples/ 文件始终为权威来源。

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

- 30+ 主题技能，从最佳实践指南提炼为 agent 可执行规则
- 支持 skills CLI / Claude Code / claude.ai / AGENTS.md / Cursor 多种接入方式
- SYNC.md 同步机制记录来源 commit 与审查决定
- evals/ 评估清单为确定性断言，不需模型与 API key

## 适用场景

- 让 AI agent 在开发中遵循 WCAG 无障碍规范
- 为项目按主题加载表单、键盘、色彩等无障碍规则
- 评估 agent 是否真正遵循无障碍指引

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI agent skills derived from `examples/` best practice guides.
> L4: Each skill distills a full example into agent-actionable rules.
> L12: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/accessibility-skills 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 61 --> 71
    line [62, 63, 64, 65, 66, 68, 69, 70, 70]
```

2026-11-27 62 → 2026-12-26 70（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cdd169b93233` · [字段定义](../../DATASET.md)*
