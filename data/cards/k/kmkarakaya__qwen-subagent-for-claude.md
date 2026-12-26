# kmkarakaya/qwen-subagent-for-claude

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kmkarakaya/qwen-subagent-for-claude) · 个人维护

**让本地免费 Qwen 写代码、Claude 规划与审查的子代理配置**

一组可克隆进项目的配置与脚本，用于在 Claude Code 中引入本地模型子代理：Claude 负责任务规划与撰写简报，Qwen Code（指向本机或局域网内的 OpenAI 兼容端点模型）在独立分支上实现代码并逐步提交，检查代理核对报告中每条声明。所有评分、token 统计与准确性判定由脚本（score.cjs、report-check.cjs 等）计算并拒绝与测量矛盾的评价。要求 Claude Code、Qwen Code、Node.js、git（Windows 需 Git Bash）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分工明确的三角色结构：Planner(Claude)/Implementer(Qwen)/Checker(Sonnet)，数字一律由脚本产出
- 本地模型承担大量 token 工作，云端模型只做规划与检查（README 称无云账单的重活本地跑）
- INDEX.md 每次运行后汇总成本（token/调用数）与质量（审查评分、缺陷等级、报告准确性）
- 支持 PR 整理脚本 pr-task.sh，自动读取 PR 信息生成简报并在多种异常下拒绝执行

## 适用场景

- 在现有项目中让本地模型承担代码实现，Claude 负责规划与验收
- 整理贡献者 PR：拉分支、生成简报、跑检查并写审查材料
- 跟踪每次任务的成本与代码质量评分

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L27: A setup that lets a **local, free model write real code in your repository** while expensive models do
> L82: |Planner / orchestrator|Claude (Claude Code)|Opens the task, writes a short English brief (checklist items `C1`, `C
> L140: - **Claude Code**, for the planning and the checking.

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/qwen-subagent-for-claude 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 21
    line [10, 15, 18, 19, 20, 20]
```

2026-12-14 10 → 2026-12-26 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e4effe3be418` · [字段定义](../../DATASET.md)*
