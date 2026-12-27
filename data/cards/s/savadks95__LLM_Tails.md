# savadks95/LLM_Tails

⭐ 17 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/savadks95/LLM_Tails) · 个人维护

**给 AI 编码 agent 安装的纪律化提示词/钩子/技能包**

LLM_Tails 是一套可安装进 AI 编码 agent 的提示词、生命周期钩子与技能，核心为一个 SKILL.md 提示词加压缩版 AGENTS.md。包含四大支柱：先理解代码、最小化改动、反幻觉验证、一致性对齐。提供 /tails-review、/tails-audit、wiki 构建与 BM25 查询、会话记忆、跨 agent 交接等 13 个命令，并含零依赖正则代码库映射器。安装支持 Claude Code 插件、Cursor、Copilot、AGENTS.md 通用路径等；会话记忆与 wiki 召回仅限 Claude Code 与 Codex。基于 Ponytail 与 Andrej Karpathy 的 LLM Wiki 两个项目合并而成。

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

- 四支柱模式：先理解、最小改动、反幻觉验证、一致性对齐
- 13 个技能命令：质量审查、仓库审计、wiki 构建/摄取/校验/BM25 查询
- 会话开始自动注入正则代码库映射（支持 10 种语言，token 预算控制）
- 跨 agent 交接文件 handoff.md 与会话记忆（脱敏、压缩后恢复）

## 适用场景

- 让 AI 编码 agent 修复 bug 时不臆造 API、不改错文件
- 为长期项目维护持久化 wiki 与架构连续性
- 多 agent 协作时通过交接文件传递工作状态
- 控制 agent 上下文预算，避免拉入大文件原始输出

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L35: LLM_Tails is a **disciplined AI coding mode** — a set of prompts, lifecycle hooks, and skills you install into your
> L83: LLM_Tails is one prompt: `skills/tails/SKILL.md`. The compact version, for agents that read a rules file, is `AGENT

## 星数曲线

```mermaid
xychart-beta
    title "savadks95/LLM_Tails 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [17, 16, 17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `60b5323059d8` · [字段定义](../../DATASET.md)*
