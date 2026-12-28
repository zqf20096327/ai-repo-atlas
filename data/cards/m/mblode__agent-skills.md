# mblode/agent-skills

⭐ 274 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**面向编码 agent 的按需技能集：审计 UI/文档/PR 与发布**

一组供编码 agent（如 Claude Code、Codex）按需调用的 skills，覆盖架构、设计、写作、质量、发布与技能创作六个类目：包括代码库架构加固、UI 设计与验证、排版/SEO/测试审计、PR 审查与发布自动化等。通过 npx skills add 命令安装到指定 agent；另附面向人类的 Taste Training 课程（首个单元免费）。MIT 许可，含用于创建和审计技能的元技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类 20+ 技能：架构、设计、写作、质量、发布、authoring
- npx skills add 一条命令安装到 codex/claude-code 等 agent
- 配套 Taste Training 课程供人类识别与修复 AI slop
- agent-skills-creator 元技能可创建并审计新技能

## 适用场景

- 让 Claude Code/Codex 按 78 条规则审计排版与 UI
- 用 tidy 对 PR 做分级审查并自动落地修复
- 自动化 npm 发布流程与 CI 关键路径提速

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L12: npx skills add mblode/agent-skills -g --agent codex claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 222 --> 278
    line [226, 227, 229, 231, 236, 239, 240, 242, 244, 245, 246, 248, 249, 250, 252, 254, 256, 259, 262, 265, 268, 270, 273, 274]
```

2026-11-29 226 → 2026-12-28 274（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f645a87039b9` · [字段定义](../../DATASET.md)*
