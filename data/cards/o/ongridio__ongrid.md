# ongridio/ongrid

⭐ 1,360 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ongridio/ongrid) · [官网](https://ongrid.cloud) · 组织维护 · 中文 README

**面向运维团队的 AI Agent：在 IM 中定位根因并处置**

以 Go 编写的自托管运维 AI Agent：接入 Slack、Telegram、Lark、DingTalk、WeCom 等双向 IM 通道，从告警触发自动调查并生成根因分析报告（关联指标/日志/链路与拓扑，可定位到源码行），支持浏览器 SSH 只读巡检、Kubernetes 集群生命周期管理、工作流编排、知识库 RAG 检索与外部 MCP 服务器接入。写操作需经过审批门控，模型由用户自行选择接入。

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

- 告警驱动的自动 RCA，根因可关联到源码行
- 协调者+专家子 Agent 架构（SRE/网络/DB）
- 反向隧道浏览器 SSH，主机零入站端口
- 写操作审批门控与 26+ 只读巡检工具

## 适用场景

- 收到告警后在 Slack/钉钉里自动查根因
- 通过 IM 让 Agent 巡检主机与 K8s 集群
- 把运维 runbook 索引进知识库供人和 Agent 检索

## 场景标签

`工作流自动化` `RAG` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **An ops AI Agent that understands your infrastructure, finds the root cause, and fixes it — right from Slack or T
> L34: - 🚨 **Auto-investigate on alert** — investigator spawns an RCA worker, writes the cause back to chat
> L40: - 🧠 **Bring your own model** — Anthropic / OpenAI / GLM / DeepSeek / Gemini / Kimi, hot routing

## 星数曲线

```mermaid
xychart-beta
    title "ongridio/ongrid 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1298 --> 1365
    line [1303, 1304, 1305, 1306, 1307, 1308, 1309, 1314, 1315, 1320, 1322, 1331, 1340, 1342, 1346, 1348, 1350, 1351, 1354, 1355, 1356, 1360, 1360]
```

2026-11-28 1,303 → 2026-12-27 1,360（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a63c8311f27` · [字段定义](../../DATASET.md)*
