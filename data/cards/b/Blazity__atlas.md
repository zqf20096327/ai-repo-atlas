# Blazity/atlas

⭐ 26 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Blazity/atlas) · [官网](https://blazity.com/atlas) · 组织维护

**一条命令为代码仓库生成各编码 agent 共享的文档结构与仓库记忆**

Atlas 是面向编码 agent 的仓库级上下文脚手架：`init` 命令生成 AGENTS.md、CLAUDE.md 及 `.ai/` 工作区（计划、研究、ADR、词汇表、记忆、评审结论），由 Claude Code、Codex、Cursor 等通过 AGENTS.md 标准共享，文件提交到 git 可在 PR 中审查。`doctor` 在 CI 中以冻结退出码做结构校验，`--fix` 确定性修复漂移，`status` 输出工作区健康与上下文预算。CLI 本地运行、无遥测、单一依赖；不执行测试、不是 agent 运行时、不生成代码。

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

- 一条 npx 命令脚手架 AGENTS.md、CLAUDE.md 与 `.ai/` 工作区
- `atlas doctor` 以冻结退出码（0/1/2）在 CI 中校验结构漂移
- 多个编码 agent（Claude Code/Codex/Cursor/Copilot/Gemini CLI）共享同一仓库文件
- 本地运行、无遥测、纯文件、仅一个依赖

## 适用场景

- 让团队多个编码 agent 在同一仓库共享架构说明与术语约定
- 在 CI 中拦截 agent 上下文文件的结构漂移
- 把计划、ADR、评审结论沉淀为可提交的仓库工件而非散落在聊天记录

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L7:  Atlas — repo-owned AI context for coding agents
> L19: Atlas (by Blazity) gives the repository one place for all of it: a unified documentation structure and plain-files 
> L128: Atlas writes the AGENTS.md standard as its entrypoint, so most agents need zero configuration:

## 星数曲线

```mermaid
xychart-beta
    title "Blazity/atlas 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `56c693572792` · [字段定义](../../DATASET.md)*
