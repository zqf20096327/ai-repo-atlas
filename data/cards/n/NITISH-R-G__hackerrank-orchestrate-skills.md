# NITISH-R-G/hackerrank-orchestrate-skills

⭐ 12 · Python · MIT · 推送 2026-10-23 · [GitHub](https://github.com/NITISH-R-G/hackerrank-orchestrate-skills) · [官网](https://www.hackerrank.com/hackerrank-orchestrate-september26) · 个人维护

**为参与 HackerRank Orchestrate 黑客松的开发者提供 agent 技能与评测工具集**

非官方的 HackerRank Orchestrate 黑客松工具包（orchestrate-kit）：包含 8 个以 markdown 编写的 agent 技能，覆盖从读题、构建 agent、测试修复到提交打包的全流程，并提供 orchestrate CLI，含工程记忆（记录被拒绝方案及 reconsider_if 条件）、mentor 提案评估器、自适应模拟面试官、提交前检查器与估算打分器。零运行时依赖、无 API key、离线运行。打分器为估算值，官方无公开评分器。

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

- 8 个 markdown 格式 agent 技能，可安装到 Claude Code 或任何读取 AGENTS.md 的 agent
- orchestrate CLI：工程记忆、mentor 提案八问评估、自适应模拟面试官
- 提交前检查器校验输出列、行覆盖、secrets 等 8 项检查并生成 submission/ 目录
- 零运行时依赖，无需 API key，全部离线运行

## 适用场景

- 参加 24 小时 HackerRank Orchestrate 黑客松时按流程构建与提交 AI agent
- 在正式上传前检查提交包是否满足题目要求
- 用模拟面试官演练 AI judge 环节的提问与追问
- 记录并查询团队在类似问题上被否决的技术方案及其重启条件

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **orchestrate-kit** is an unofficial toolkit for HackerRank Orchestrate: eight agent skills for the 24-hour challen
> L68: Claude Code (installed by script), and any agent that reads `AGENTS.md` (Codex, Cursor, GitHub Copilot, Gemini CLI 
> L126: Zero runtime dependencies. No API key. Everything runs offline.

## 星数曲线

```mermaid
xychart-beta
    title "NITISH-R-G/hackerrank-orchestrate-skills 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `751301f0eca8` · [字段定义](../../DATASET.md)*
