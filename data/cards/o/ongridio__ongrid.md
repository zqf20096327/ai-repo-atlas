# ongridio/ongrid

⭐ 1,365 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ongridio/ongrid) · [官网](https://ongrid.cloud) · 组织维护 · 中文 README

**运维 AI Agent：在 IM 中定位基础设施根因并执行修复**

以 Go 编写的自托管运维 AI Agent，接入 Slack/Telegram/Lark/DingTalk/WeCom 等双向 IM 通道，对接 Prometheus/Loki/Tempo/Grafana 等可观测性栈，提供根因分析（RCA）、告警自动调查、拓扑影响范围分析、浏览器 SSH、远程执行与 RAG 知识/代码检索。采用 Coordinator+Specialist 多 Agent 架构（SRE/网络/DB 子代理），支持注册外部 MCP 服务器，带审批与写入门控。通过 Linux 二进制包 install.sh 一键部署，Edge 拨出连接、无入站端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 告警触发自动调查，RCA worker 将根因写回聊天
- 拓扑遍历 + 指标/日志/链路关联，根因定位到源码行
- BYOM 热路由：Anthropic/OpenAI/GLM/DeepSeek/Gemini/Kimi 等
- 零入站端口：Edge 主动外连，26+ 只读巡检工具全量审计

## 适用场景

- 值班时在 Slack/Telegram 里让 Agent 调查告警根因
- 用工作流编排把告警、代理、通知串成可复用自动化
- 通过浏览器 SSH 免密进入主机做巡检
- 将 runbook 与事故历史索引成 Agent 与人共用的知识库

## 场景标签

`多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **An ops AI Agent that understands your infrastructure, finds the root cause, and fixes it — right from Slack or T
> L33: - 🤖 **Coordinator + Specialist agents** — coordinator dispatches to SRE / network / DB sub-agents
> L40: - 🧠 **Bring your own model** — Anthropic / OpenAI / GLM / DeepSeek / Gemini / Kimi, hot routing

## 星数曲线

```mermaid
xychart-beta
    title "ongridio/ongrid 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1301 --> 1370
    line [1306, 1307, 1308, 1309, 1314, 1315, 1320, 1322, 1331, 1340, 1342, 1346, 1348, 1350, 1351, 1354, 1355, 1356, 1360, 1362, 1365, 1365]
```

2026-12-04 1,306 → 2027-01-02 1,365（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `84429f108e10` · [字段定义](../../DATASET.md)*
