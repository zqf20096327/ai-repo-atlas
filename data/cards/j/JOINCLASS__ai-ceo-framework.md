# JOINCLASS/ai-ceo-framework

⭐ 63 · HTML · MIT · 推送 2026-12-03 · [GitHub](https://github.com/JOINCLASS/ai-ceo-framework) · [官网](https://joinclass.co.jp/?utm_source=github&utm_medium=repo&utm_campaign=dx-cta-2026-11) · 组织维护 · 中文 README

**基于 Claude Code 的单人公司多 Agent 运营框架**

提供 15 个角色化 AI Agent（CTO/CMO/CFO/法务/HR 等）、5 个可复用技能与一个 CLAUDE.md 编排器，面向一人公司按部门运行业务任务。关键机制包括：外部动作须经审批管道（草稿→CEO 审核→执行）、新举措前设置六阶段假设验证关卡、无人值守部门以每日计划 YAML 驱动并由独立只读 Agent 做质量把关，审计写入本地 JSONL 日志。无人值守脚本需 Python 3 与 PyYAML；子 Agent 功能要求 Claude Code Max 计划或 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个角色化 Agent 与 5 个技能，编排器自动发现新 Agent 文件
- 外部动作审批管道：草稿→审核→执行
- 独立只读 Agent 质量门与失败重试/上报机制
- 本地数据留存于 .company/ 目录

## 适用场景

- 一人公司用多 Agent 分管开发、营销、财务等部门
- 对外发文/发票/部署前增加人工审批环节
- 无人值守部门按每日计划自动执行任务

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: ## Run Your Entire Company with Claude Code
> L72: The brain of the system. A single CLAUDE.md that:
> L164: Open Claude Code in your project directory. Just talk naturally:

## 星数曲线

```mermaid
xychart-beta
    title "JOINCLASS/ai-ceo-framework 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 60 --> 64
    line [61, 62, 61, 62, 63, 63]
```

2026-11-18 61 → 2026-12-06 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `daa03415ce34` · [字段定义](../../DATASET.md)*
