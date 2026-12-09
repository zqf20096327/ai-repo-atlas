# easyshell-ai/easyshell

⭐ 109 · Java · MIT · 推送 2026-12-07 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**面向运维团队的自托管 Linux 服务器 AI 操作工作台**

自托管的服务器运维工作台，覆盖主机与集群管理、多主机终端与文件操作、脚本库与任务中心、风险登记与审计日志。AI 部分包括：基于实时主机上下文的 AI 对话（工具调用、子代理、会话任务）、带 AI 分析与人工审批门的版本化工作流引擎，以及定时 AI 巡检生成报告。通过一条 curl 命令安装，安装器自动准备 Docker 并启动服务栈；架构为 Java 服务端加 Go 单二进制 Agent，最低建议 2 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 对话集成工具调用、子代理、人工审批门与项目笔记
- 可视化工作流引擎：版本化 runbook、条件分支、AI 分析、审批门
- 风险登记簿区分观测事实与 AI 评估，保留证据与处置历史
- 多主机终端与文件工作区（最多十台并排）

## 适用场景

- 排查多台 Linux 服务器的磁盘增长等异常
- 把常用运维流程沉淀为带审批门的版本化 runbook
- 定时 AI 巡检生成主机报告并留存审计记录
- 按环境或服务分组管理服务器集群状态

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L19: EasyShell is for operators and DevOps teams managing multiple Linux servers. Start in AI chat and use host status, 
> L70: - **AI chat as the operations workspace** — live host context, plans, scripts, and approvals in one conversation.
> L98: Open up to ten hosts side by side. Use the terminal to work across hosts and track their output. The file workspace

## 星数曲线

```mermaid
xychart-beta
    title "easyshell-ai/easyshell 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 76 --> 112
    line [79, 83, 84, 88, 93, 109]
```

2026-12-02 79 → 2026-12-09 109（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `2bc7325b385a` · [字段定义](../../DATASET.md)*
