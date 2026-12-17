# mxyhi/ok-skills

⭐ 520 · Shell · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mxyhi/ok-skills) · 个人维护 · 中文 README

**AI 编码 agent 的技能与 AGENTS.md 工作流清单**

收录并整理 20 个可复用的 SKILL.md 技能目录，面向 Codex、Claude Code、Cursor、OpenClaw 等兼容工具，通过 git clone 到 ~/.agents/skills/ 目录即可使用。技能按研究文档、规划提示、自动化测试、前端设计等用例分类，含文件式规划、文档检索、浏览器自动化、安全审计等；另提供 CLAUDE_AGENTS.md 全局指令模板，部分技能从上游仓库 vendored 并保留原许可。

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

- 20 个顶层技能目录，clone 后目录布局即符合 AGENTS.md 工作流约定
- 按用例分类：Research & Docs、Planning & Prompting、Automation & QA、Frontend & Design
- 提供 CLAUDE_AGENTS.md 全局指令模板（多 agent 偏好、TypeScript 约定等）
- 部分技能 vendored 自上游仓库并注明来源与提交哈希

## 适用场景

- 为多个 AI 编码 agent 沉淀可跨项目复用的技能
- 在 AGENTS.md/CLAUDE.md 中配置技能触发规则
- 让 agent 使用浏览器自动化、文档检索、安全审计等能力

## 场景标签

`编码 Agent` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: Curated AI coding agent skills and `CLAUDE.md` / `AGENTS.md` playbooks for Codex, Claude Code, Cursor, OpenClaw, Aut
> L11: This repo currently bundles **20 reusable skills**, all maintained as top-level skill directories in this repo. Clo

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/ok-skills 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 515 --> 521
    line [516, 517, 518, 519, 518, 520, 520]
```

2026-11-18 516 → 2026-12-17 520（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `391f77c39fc0` · [字段定义](../../DATASET.md)*
