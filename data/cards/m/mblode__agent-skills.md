# mblode/agent-skills

⭐ 242 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**给编码 agent 用的按需技能集，覆盖设计、写作与交付审查**

一组面向编码 agent 的按需技能（skills），通过 npx skills 命令安装到 codex、claude-code 等 agent。技能按 Architecture、Design、Writing、Quality、Shipping、Authoring 六类组织，含代码库架构设计、UI 设计与验证、去 AI 痕迹写作、排版审计、PR 审查、发布自动化等；另面向人类提供 Taste Training 课程，首个单元免费。MIT 许可。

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

- 六类约 28 个技能：架构、设计、写作、质量、交付、创作
- ui-verification 运行九项浏览器探针并做前后截图比对
- typography-audit 含 78 条排版规则，dx-audit 含 38 条规则
- npx skills add 一条命令安装到多个 agent

## 适用场景

- 让 Claude Code/Codex 在开发流程中调用 UI 审计与 PR 审查技能
- 为团队产出去 AI 痕迹的文档、帖子与 README
- 审计仓库对 agent 的友好程度并生成 AGENTS.md

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L12: npx skills add mblode/agent-skills -g --agent codex claude-code -y
> L19: ## Skills

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 189 --> 246
    line [193, 194, 198, 201, 202, 203, 209, 210, 211, 215, 216, 220, 223, 226, 227, 229, 231, 236, 239, 240, 242]
```

2026-11-10 193 → 2026-12-09 242（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ab0602e5f648` · [字段定义](../../DATASET.md)*
