# mxyhi/ok-skills

⭐ 520 · Shell · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mxyhi/ok-skills) · 个人维护 · 中文 README

**AI 编程 agent 的技能策展仓库：为 Codex/Claude Code 等提供 26 个可复用技能**

以 SKILL.md/AGENTS.md 格式组织的技能聚合仓库，收录 26 个技能与 Claude Code/Codex 指令 playbook，克隆到 ~/.agents/skills/ 即可被兼容工具读取。技能按研究文档、规划提示、自动化 QA、前端设计分类，含文件式规划、文档检索、浏览器与桌面自动化、安全审计等；部分技能自上游仓库 vendored 并保留原许可。使用前需自行安装 gh、ax CLI 等前置工具。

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

- 26 个顶级目录技能，克隆即用，匹配 AGENTS.md 工作流布局
- 提供 CLAUDE_AGENTS.md 播本供 Claude Code/Codex 全局指令复用
- 多个技能 vendored 自 vercel-labs、mattpocock 等上游并保留原许可
- 按研究/规划/QA/前端四类用例组织，多语言 README

## 适用场景

- 为 Codex/Claude Code/Cursor 等 agent 查找可复用技能而非临时 prompt
- 维护跨项目可移植的 CLAUDE.md/AGENTS.md 工作流
- 让 agent 获得浏览器自动化、桌面操作、安全审计等现成能力

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9: Curated AI coding agent skills and `CLAUDE.md` / `AGENTS.md` playbooks for Codex, Claude Code, Cursor, OpenClaw, Aut
> L11: This repo currently bundles **26 reusable skills**, all maintained as top-level skill directories in this repo. Clo
> L13: If you are looking for **Codex skills**, **Claude Code skills**, **Cursor skills**, **OpenClaw skills**, reusable *

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/ok-skills 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-10", "2026-12-16"]
    y-axis "stars" 515 --> 521
    line [516, 517, 518, 519, 518, 520]
```

2026-11-17 516 → 2026-12-16 520（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6d7ba3476830` · [字段定义](../../DATASET.md)*
