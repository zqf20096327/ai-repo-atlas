# ongridio/ongrid

⭐ 1,307 · Go · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/ongridio/ongrid) · [官网](https://ongrid.cloud) · 组织维护 · 中文 README

**运维 AI Agent：理解基础设施、定位根因并修复，接入 IM**

面向 SRE/运维团队的 AI Agent 平台，部署在服务器侧并通过 Slack、Telegram、Lark、DingTalk、WeCom 等双向 IM 通道交互。提供协调者+专长子代理架构、告警驱动的自动 RCA 调查、拓扑关联与代码行级归因、浏览器 SSH 反向隧道、只读 bash 沙箱与 26+ 检查工具、审批写门槛。内置 Prometheus+Loki+Tempo+Grafana 可观测栈，支持 Kubernetes 生命周期管理与网络设备管理。以 release tar 包提供，install.sh 一键自托管，要求 Ubuntu 22.04+/Debian 12+/RHEL/Rocky 9，支持 linux-amd64 与 linux-arm64，提供国内 CDN 镜像下载。模型可自选热路由。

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

- 协调者派发 SRE/网络/DB 专长子代理的 Agent 架构
- 告警触发自动调查，RCA 归因可定位到源码行
- 零入站端口设计：Edge 反向拨出，浏览器 SSH 免密免跳板
- 接入 MCP 服务器并内置知识库（runbook/事故历史/代码索引）

## 适用场景

- 在 Slack/钉钉里让 AI 调查告警并给出根因报告
- 构建触发器+代理+审批的可重复运维自动化流程
- 索引 runbook 与事故历史供人和 Agent 共同检索
- 纳管 Kubernetes 集群与网络设备并可视化拓扑爆炸半径

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **An ops AI Agent that understands your infrastructure, finds the root cause, and fixes it — right from Slack or T
> L33: - 🤖 **Coordinator + Specialist agents** — coordinator dispatches to SRE / network / DB sub-agents
> L40: - 🧠 **Bring your own model** — Anthropic / OpenAI / GLM / DeepSeek / Gemini / Kimi, hot routing

## 星数曲线

```mermaid
xychart-beta
    title "ongridio/ongrid 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1211 --> 1315
    line [1245, 1219, 1267, 1272, 1275, 1277, 1278, 1279, 1282, 1284, 1291, 1294, 1296, 1301, 1303, 1304, 1305, 1306, 1307]
```

2026-11-02 1,245 → 2026-12-05 1,307（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `88f0fc538060` · [字段定义](../../DATASET.md)*
