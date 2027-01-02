# Blazity/atlas

⭐ 26 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Blazity/atlas) · [官网](https://blazity.com/atlas) · 组织维护

**一条命令为任意仓库生成编码 agent 共享的文档与记忆结构**

Atlas 是面向编码 agent 的仓库级文档脚手架 CLI：`atlas init` 生成 AGENTS.md、CLAUDE.md 与 `.ai/` 工作区（计划、研究、ADR、记忆、词汇表、评审结论），多个 agent 通过 `.ai/config.json` 路由产物位置；`atlas doctor` 在 CI 中以冻结退出码校验结构漂移并可确定性修复，`atlas status` 输出工作区健康与上下文预算。纯本地文件、不发送遥测。通过 npm 安装，支持 minimal 模板与可选技能（atlas-propose）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 init 命令生成 AGENTS.md、CLAUDE.md 与 `.ai/` 工作区
- Claude Code、Cursor、Codex、Copilot、Gemini CLI 共享同一套仓库内文件
- atlas doctor 提供冻结退出码的结构校验（CI 门禁）与确定性 --fix
- 拒绝脏 worktree、幂等重跑、--dry-run 预览

## 适用场景

- 为多 agent 协作的项目建立统一文档与记忆结构
- 在 CI 中用 atlas doctor 门禁防止文档漂移
- 保留既有工作流的同时渐进接入 agent 文档规范

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  One command gives every coding agent the same documentation structure, repo memory, and AGENTS.md —
> L19: Atlas (by Blazity) gives the repository one place for all of it: a unified documentation structure and plain-files 
> L21: - ⚡ **One command** — `npx @blazity-atlas/core init` scaffolds AGENTS.md, CLAUDE.md, and a complete `.ai/` workspac

## 星数曲线

```mermaid
xychart-beta
    title "Blazity/atlas 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fa633a7e6822` · [字段定义](../../DATASET.md)*
