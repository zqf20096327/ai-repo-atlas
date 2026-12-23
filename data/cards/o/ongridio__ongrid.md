# ongridio/ongrid

⭐ 1,354 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ongridio/ongrid) · [官网](https://ongrid.cloud) · 组织维护 · 中文 README

**面向运维团队的 AI 值班代理：从 IM 诊断并修复基础设施故障**

Ongrid 是一个部署在自有服务器上的运维 AI Agent：接入 Slack/Telegram/Lark/DingTalk/WeCom 等 IM 通道，从告警自动启动 RCA 调查，沿服务拓扑关联指标/日志/链路并定位根因，支持浏览器 SSH 只读巡检、Kubernetes 集群纳管与升级、工作流自动化与知识库（runbook/代码）检索。模型可自选（Anthropic/OpenAI/GLM/DeepSeek/Gemini/Kimi 等热切换），危险写操作须经审批门。通过 release 压缩包配合 install.sh 一键安装，内置 Prometheus+Loki+Tempo+Grafana 可观测栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 告警驱动的自动调查：生成根因分析并回写到聊天通道
- 协调者+专家子代理架构（SRE/网络/DB），26+ 只读巡检工具且全程审计
- 零入站端口设计：Edge 外拨连接，支持浏览器 SSH 反向隧道
- 自选模型热路由，支持 MCP 服务器接入外部工具

## 适用场景

- 值班告警触发后自动做根因分析并反馈到 IM 群
- 通过聊天机器人远程巡检主机与 Kubernetes 工作负载
- 把 runbook 与事故历史建库供人和 agent 共同检索
- 为生产变更设置审批与写操作策略边界

## 场景标签

`工作流自动化` `聊天机器人` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **An ops AI Agent that understands your infrastructure, finds the root cause, and fixes it — right from Slack or T
> L33: - 🤖 **Coordinator + Specialist agents** — coordinator dispatches to SRE / network / DB sub-agents
> L40: - 🧠 **Bring your own model** — Anthropic / OpenAI / GLM / DeepSeek / Gemini / Kimi, hot routing

## 星数曲线

```mermaid
xychart-beta
    title "ongridio/ongrid 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1288 --> 1360
    line [1294, 1296, 1301, 1303, 1304, 1305, 1306, 1307, 1308, 1309, 1314, 1315, 1320, 1322, 1331, 1340, 1342, 1346, 1348, 1350, 1351, 1354, 1354]
```

2026-11-24 1,294 → 2026-12-23 1,354（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `faa849a42948` · [字段定义](../../DATASET.md)*
