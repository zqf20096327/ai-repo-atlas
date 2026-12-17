# easyshell-ai/easyshell

⭐ 115 · Java · MIT · 推送 2026-12-16 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**面向 Linux 服务器运维团队的自托管 AI 运维工作区**

自托管的 Linux 服务器运维工作区：以对话为入口，结合实时主机上下文进行调查，AI 可提出需人工审批的变更建议。功能覆盖多主机终端与文件工作台（最多十台并排）、主机安全风险登记、版本化可视化工作流（含审批门）、脚本库与任务中心、定时 AI 巡检与审计日志，并提供知识库、Script Market runbook、MCP 只读工具接入与敏感数据过滤。提供 Linux 一键安装脚本，依赖 Docker，支持 x86_64/aarch64，基准测试使用 100 个容器接入单个控制器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 对话结合实时主机上下文、子代理委派与人工审批门
- 多主机终端与文件工作台，最多十台主机并排操作
- 版本化工作流引擎，含条件、AI 分析与人工审批步骤
- 风险分级执行控制：高风险命令需确认，全程审计追踪

## 适用场景

- 值班时用 AI 调查主机磁盘异常等运维问题并复用 runbook
- 批量管理多台 Linux 服务器的终端、文件与脚本分发
- 为发布、巡检等流程建立带审批门的可视化工作流
- 定时 AI 巡检主机并生成报告与审计记录

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source, self-hosted AI workspace for server operations.
> L39: **Start in chat with the context this question needs.** Select the relevant hosts and ask the assistant to look int
> L90: - **AI chat as the operations workspace** — live host context, plans, scripts, and approvals in one conversation.

## 星数曲线

```mermaid
xychart-beta
    title "easyshell-ai/easyshell 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 76 --> 118
    line [79, 83, 84, 88, 93, 109, 110, 113, 114, 115, 115]
```

2026-12-02 79 → 2026-12-17 115（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `573b03a652a8` · [字段定义](../../DATASET.md)*
