# mgifford/accessibility-skills

⭐ 65 · JavaScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/mgifford/accessibility-skills) · [官网](https://mgifford.github.io/accessibility-skills/) · 个人维护

**面向 AI agent 的无障碍开发技能合集，源自最佳实践指南**

该仓库将一组无障碍最佳实践文档蒸馏为可被 AI agent 加载的 SKILL.md 技能，覆盖表单、色彩对比、键盘、SVG、图表、地图等约 30 个主题，另含基于 Playwright+axe 的 CLI 审计封装技能。安装方式包括 npx skills CLI、打包为 .skill 放入 Claude Code 目录、粘贴到 claude.ai 项目指令，或经 AGENTS.md/.cursorrules 引用。每个技能目录带 SYNC.md 记录来源与同步状态，并提供 npm 脚本做确定性校验，评估清单不调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个主题技能从 examples/ 最佳实践文档蒸馏而来，SYNC.md 记录同步来源与提交
- 支持 npx skills CLI、Claude Code 归档、claude.ai 项目、AGENTS.md 四种安装路径
- 评估清单使用确定性断言，常规检查不需要模型或 API key
- 技能含负面护栏：禁止无依据的合规声明与虚构辅助技术测试

## 适用场景

- 让编码 agent 在开发表单、图表等组件时遵循无障碍规则
- 对项目做无障碍审计并输出 bug 报告
- 在不依赖扫描器（如 axe）的场景下用 AI 辅助评审无障碍问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: AI agent skills derived from `examples/` best practice guides.
> L14: |Skill|Derived from|Install|
> L98: This repository follows the standard `skills/` directory layout, making it compatible with the `skills` CLI:

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/accessibility-skills 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 60 --> 66
    line [61, 62, 63, 64, 65, 65]
```

2026-11-19 61 → 2026-12-18 65（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c14f74e5811a` · [字段定义](../../DATASET.md)*
