# easyshell-ai/easyshell

⭐ 128 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**自托管 AI 工作区：Linux 服务器运维的调查、审批与修复**

面向 Linux 服务器运维的自托管工作区，提供主机与集群管理、规则引擎、AI 风险评估、定时巡检、知识库、可视化 runbook 工作流、脚本库与多主机终端。AI 聊天基于渐进式工具发现接入主机上下文，修复提议需经审批门控，支持 Allow once/Always allow 两级授权并独立复测验证。架构为 Java Server + Go Agent + React Web，数据层用 MySQL 与 Redis，通过 Docker 交付，MIT 许可。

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

- AI 聊天接入主机上下文，Plan 模式只提提议不授权执行
- 风险分类、审批门控、主机身份代际围栏与审计追踪
- 100 容器 Agent 基准：2 vCPU/2 GiB 控制器承载 100 主机在线
- 可视化 runbook 工作流，发布后版本化且不可变

## 适用场景

- 排查多台 Linux 服务器的磁盘/日志/资源问题
- 告警触发后由 AI 提出修复方案并经人工审批执行
- 用 runbook 工作流沉淀可复用的运维流程
- 集中管理多集群主机的终端、文件与任务历史

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source, self-hosted AI workspace for Linux server operations.
> L89: **Requirements:** Ubuntu 22.04–26.04, Debian 12/13 and derivatives (Linux Mint, Pop!_OS, Kali, Raspbian); RHEL/Rock
> L126: Build a reusable runbook on the canvas with scripts, conditions, AI analysis, notifications, and human approval st

## 星数曲线

```mermaid
xychart-beta
    title "easyshell-ai/easyshell 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 75 --> 132
    line [79, 83, 84, 88, 93, 109, 110, 113, 114, 115, 122, 123, 124, 128, 128]
```

2026-12-02 79 → 2027-01-01 128（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7bdffd6ec9d4` · [字段定义](../../DATASET.md)*
