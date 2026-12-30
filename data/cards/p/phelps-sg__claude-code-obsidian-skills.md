# phelps-sg/claude-code-obsidian-skills

⭐ 14 · Python · 推送 2026-12-20 · [GitHub](https://github.com/phelps-sg/claude-code-obsidian-skills) · 个人维护

**把 Obsidian 仓库变成人与 AI 共享知识库的 Claude Code 技能集**

以 Claude Code 插件形式提供的五个技能与配套 pkm 命令行工具：为 Obsidian vault 定义笔记约定，每次会话修改以 commit 记录会话与模型来源，每条论断带固定版本的引用（vault 内笔记、git 文件、任意文件、网页），pkm stale 可判定引用是否失效。通过 Hooks 实现笔记认领与并发会话隔离，冲突以标注方式记录而非覆盖。附 Vault Auditor 周期审计、Notion/Confluence 同步和 Kanban 看板生成。要求 Claude Code 2.1.275+、git、Python 3.9+，仅支持 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次会话修改生成带会话/模型署名的 git commit，pkm blame 逐行归属
- 引用钉住所读版本，pkm stale 计算 cited 行 intact/changed/moved/gone
- Hooks 实现笔记认领、二次编辑拒绝、崩溃后 claim 过期回收
- 冲突按 stale/contested/resolved 分类记录，审计按图结构报告

## 适用场景

- 让 Claude Code 会话先查共享知识库再从头检索
- 多人多会话同时向同一 vault 写笔记而不互相覆盖
- 定期审计笔记中的矛盾、失效引用与无依据论断
- 把 Notion/Confluence 外部知识同步进 vault 并记录版本

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code plugin that turns an Obsidian vault into a shared knowledge base for human and AI collaboration. The s
> L22: Requires Claude Code 2.1.275 or later, git, Python 3.9 or later, and Linux or macOS.
> L17: |**`pkm`**|a command on the Bash tool's `PATH`|Commits, citations, staleness checks, line-by-line authorship, per-n

## 星数曲线

```mermaid
xychart-beta
    title "phelps-sg/claude-code-obsidian-skills 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `435c412a54d5` · [字段定义](../../DATASET.md)*
