# easyshell-ai/easyshell

⭐ 115 · Java · MIT · 推送 2026-12-16 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**面向 Linux 服务器运维团队的自托管 AI 运维工作台**

自托管部署的 AI 运维工作区，面向管理多台 Linux 服务器的运维与 DevOps 团队。功能覆盖 AI 对话（带工具调用、子代理、人工审批门）、多主机终端与文件工作区、主机安全管理与风险登记、版本化 Runbook 工作流引擎、脚本库与任务中心、定时 AI 巡检和审计日志。执行侧提供基于风险的调度控制：命令派发前分级，高风险操作需确认，AI 上下文做敏感数据过滤。通过一行安装脚本部署在 Linux 主机上，架构为 Java 服务端加 Go 单二进制 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 对话集成主机上下文、工具调用、子代理与人工审批门
- 风险分级调度：命令派发前分类，高风险操作需显式确认
- 版本化 Runbook 工作流，含条件分支、AI 分析与审批节点
- 最多十台主机并排的多主机终端与文件传输工作区

## 适用场景

- 通过 AI 对话排查多台服务器上的磁盘增长等问题
- 将常见运维流程固化为带审批门的版本化 Runbook
- 集中查看主机集群健康状态与安全风险登记
- 对服务器操作保留完整审计记录便于交接复盘

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source, self-hosted AI workspace for server operations.
> L19: EasyShell is for operators and DevOps teams managing multiple Linux servers. Start in AI chat and use host status, 
> L70: - **AI chat as the operations workspace** — live host context, plans, scripts, and approvals in one conversation.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `64ac27025a0b` · [字段定义](../../DATASET.md)*
