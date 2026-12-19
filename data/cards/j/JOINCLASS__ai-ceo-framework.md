# JOINCLASS/ai-ceo-framework

⭐ 67 · HTML · MIT · 推送 2026-12-03 · [GitHub](https://github.com/JOINCLASS/ai-ceo-framework) · [官网](https://joinclass.co.jp/?utm_source=github&utm_medium=repo&utm_campaign=dx-cta-2026-11) · 个人维护

**一人公司运营的多 agent 框架，基于 Claude Code**

该框架提供 15 个按角色定义的 AI agent（CTO/CMO/CFO 等 11 个部门）、6 个可复用技能、CLAUDE.md 编排器与 steering 权限文件，用于在 Claude Code 中以自然语言驱动公司日常运营。机制包括：外部动作须经审批管道（draft→approve/reject→执行）、可选的无人值守部门脚本（cron/launchd 调度、独立只读 agent 质量门、审计日志）、六阶段假设验证门。依赖 Claude Code 订阅；无人值守脚本需 Python 3 + PyYAML。README 中此前不可核查的数据已被替换为可核查版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个部门角色 agent 与 6 个可调用技能文件
- 外部动作审批管道与独立只读 agent 质量门
- YAML 定义部门模型/工具/时限，cron/launchd 无人值守运行
- 六阶段假设验证门与审计日志（events.jsonl）

## 适用场景

- 一人公司用自然语言让各职能部门 agent 执行任务
- 对外发邮件/发帖/部署前经审批队列人工把关
- 按日计划无人值守运行部门任务并自动质检

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: ## Run Your Entire Company with Claude Code
> L34: ## What's Inside
> L71: ### Orchestrator (`CLAUDE.md`)

## 星数曲线

```mermaid
xychart-beta
    title "JOINCLASS/ai-ceo-framework 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 60 --> 68
    line [61, 62, 61, 62, 63, 64, 65, 66, 67, 67]
```

2026-11-20 61 → 2026-12-19 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7bcd92f61f19` · [字段定义](../../DATASET.md)*
