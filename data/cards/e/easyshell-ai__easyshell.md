# easyshell-ai/easyshell

⭐ 123 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**自托管 Linux 服务器运维 AI 工作台：诊断、审批、修复**

面向 Linux 服务器运维的自托管 AI 工作台，由 Java Server 与 Go Agent 组成。AI Chat 结合主机实时上下文做故障排查，提出修复建议但需人工审批；支持告警触发的 AI 运维（allow once/always allow 两级授权与复测验证）、可视化 runbook 工作流、多主机终端与文件管理、风险登记、规则引擎、调度巡检与审计。单控制器 2 vCPU/2 GiB 内存基准下管理 100 个容器 Agent。提供一键安装脚本与 Docker 部署。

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

- AI Chat 基于主机实时证据提方案，Plan 模式不授权执行修复
- AI Operations 支持告警触发与两级授权（allow once/always allow），修复需复测验证
- 可视化 runbook 画布含 AI 分析与人工审批节点，发布后版本化
- 风险分级调度、敏感数据过滤与审计追踪等执行控制

## 适用场景

- 排查服务器磁盘、日志等故障并按建议审批执行修复
- 为重复性巡检构建可复用的运维工作流
- 多主机批量管理与集群资源监控
- 运维团队留存审批与操作审计记录

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source, self-hosted AI workspace for Linux server operations.
> L41: **Server and Agent.** The Server checks the execution mode, target scope, permissions and required approvals before
> L108: Build a reusable runbook on the canvas with scripts, conditions, AI analysis, notifications, and human approval st

## 星数曲线

```mermaid
xychart-beta
    title "easyshell-ai/easyshell 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 75 --> 127
    line [79, 83, 84, 88, 93, 109, 110, 113, 114, 115, 122, 123, 123]
```

2026-12-02 79 → 2026-12-24 123（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d4c4f5b2162a` · [字段定义](../../DATASET.md)*
