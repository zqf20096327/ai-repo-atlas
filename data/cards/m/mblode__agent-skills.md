# mblode/agent-skills

⭐ 245 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**给编码 agent 用的按需技能集：UI 审计、写作、PR 与发布**

面向 Claude Code、Codex、Cursor 等编码 agent 的技能（skills）集合，通过 npx skills 命令安装，覆盖架构（代码库设计、Next.js/CLI 脚手架）、设计（UI 设计与验证、动画、演示文稿）、写作（叙事、解释、代笔）、质量（Ax/Dx 审计、排版、SEO、测试修剪）、发布（PR 创建与守护、changesets 发版、CI 提速）及技能创作本身。另附面向人类的 Taste Training 课程，首个单元免费。MIT 许可。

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

- 通过 npx skills add 一条命令安装，可指定目标 agent（codex/claude-code）
- 技能覆盖架构、设计、写作、质量、发布、创作六大类
- 面向人类的 Taste Training 课程，识别与修复 AI slop
- agent-ready-repo / agents-md 等技能使仓库可被多个 agent 读取同一套指令

## 适用场景

- 让编码 agent 按 78 条排版规则或 38 条 DX 规则审计我的项目
- 用 planning/tidy 做带证据的执行计划与 PR 审查
- 给仓库配置 AGENTS.md，让多个编码 agent 读取同一指令
- 用 autoskill/changesets 流程自动化 npm 发版

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L12: npx skills add mblode/agent-skills -g --agent codex claude-code -y
> L19: ## Skills

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 198 --> 249
    line [202, 203, 209, 210, 211, 215, 216, 220, 223, 226, 227, 229, 231, 236, 239, 240, 242, 244, 245, 245]
```

2026-11-14 202 → 2026-12-13 245（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3c57a4d40a96` · [字段定义](../../DATASET.md)*
