# mxyhi/ok-skills

⭐ 523 · Shell · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mxyhi/ok-skills) · 个人维护 · 中文 README

**AI 编码 agent 的技能与 AGENTS.md 玩法合集**

策展式的 AI 编码 agent 技能仓库：捆绑 17 个可复用技能目录，覆盖文件式规划、文档查询、浏览器自动化、安全审计、图标检索、TDD 等用途，按场景分类组织并给出触发规则写法。以 git clone 方式装入 ~/.agents/skills 目录即可被 Codex、Claude Code、Cursor 等兼容 SKILL.md 的工具识别；另提供面向 Claude Code 的 CLAUDE_AGENTS.md 全局指令模板。部分技能为 vendor 自上游仓库并保留原始许可；部分技能依赖外部 CLI（ax、gh）或浏览器环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个可复用技能，按研究文档/规划提示/自动化QA/前端设计分类
- git clone 至 ~/.agents/skills 即被多款编码 agent 识别
- CLAUDE_AGENTS.md 提供可合并的 Claude Code/Codex 全局指令模板
- 标注 vendor 技能的上游来源与保留许可（MIT、CC BY 4.0）

## 适用场景

- 为 Codex/Claude Code/Cursor 挑选即装即用的编码技能
- 维护跨项目可移植的 AGENTS.md/CLAUDE.md 工作流
- 复用文件式规划、文档查询、浏览器自动化等技能触发规则

## 场景标签

`编码 Agent` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: Curated AI coding agent skills and `CLAUDE.md` / `AGENTS.md` playbooks for Codex, Claude Code, Cursor, OpenClaw, Aut
> L11: This repo currently bundles **17 reusable skills**, all maintained as top-level skill directories in this repo. Clo
> L124: ### Top-Level Skills

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/ok-skills 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 517 --> 524
    line [518, 519, 518, 520, 521, 522, 523, 523]
```

2026-12-02 518 → 2026-12-31 523（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c0405d2d6b7a` · [字段定义](../../DATASET.md)*
