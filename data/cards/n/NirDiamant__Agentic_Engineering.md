# NirDiamant/Agentic_Engineering

⭐ 38 · Python · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/NirDiamant/Agentic_Engineering) · [官网](https://www.diamant-ai.com/courses?utm_source=github&utm_medium=repo-homepage&utm_campaign=agentic-engineering) · 个人维护

**为 coding agent 自动生成项目记忆文档层并打分的工具**

面向使用 Claude Code、Codex、Cursor 等 coding agent 的开发者：该工具让 agent 冷答 5 个关于仓库的问题，从真实代码生成 docs/ 记忆层（含 TECH_STACK.md 等指令文件与评分卡），再重新作答并输出前后分数，同时统计自身文档与代码矛盾的条目数。支持团队/monorepo 批量扫描（--owner 按 CODEOWNERS 限定范围），全部在本机运行、不外传代码。限制：仅 Claude Code 有子代理可做独立复核，其他工具产出为初稿；不提供 hook/CI 强制层。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷答 5 题前后对比的打分机制与矛盾声明计数
- 一行提示词即可运行，兼容 Claude Code/Codex/Cursor 等可克隆读取的 agent
- 团队批量扫描与 monorepo --owner 按团队目录分别评分
- CLAUDE.md 每回合读取、docs/ 按需加载的分层结构

## 适用场景

- 新 agent 接手已有仓库时补齐架构与决策上下文
- 团队批量评估各仓库 agent 记忆覆盖情况
- monorepo 中按 CODEOWNERS 评估本团队目录

## 场景标签

`Agent 记忆` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L8:  This finds out. It asks your agent five questions about your repo, cold, writes a small <code>docs/</code> layer fr
> L32: That line works in Claude Code, Codex, Cursor and any agent that can clone and read. In Claude Code it is also a pl
> L22: > **Not a Spec Kit replacement.** Spec Kit writes a spec, then builds the code from it. This reads the code you alr

## 星数曲线

```mermaid
xychart-beta
    title "NirDiamant/Agentic_Engineering 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-25", "2026-12-07"]
    y-axis "stars" 32 --> 39
    line [33, 35, 36, 37, 38, 38]
```

2026-11-07 33 → 2026-12-07 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8d1d52467823` · [字段定义](../../DATASET.md)*
