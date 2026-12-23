# Sec-Link/Argus-Agentic-SOC-Platform

⭐ 1,615 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Sec-Link/Argus-Agentic-SOC-Platform) · [官网](https://siem.seclink.info) · 组织维护 · 中文 README

**给安全运营团队的开源 AI 原生 SOC 平台**

Argus 定位为开源的 AI 原生 Agentic SOC 平台，可整体部署为安全运营平台或接入既有安全生态。产品把告警接入与检索、工单管理、CMDB 资产上下文、仪表盘、关联检测规则（Sigma）、工作流编排整合为一，并提供安全方向的 AI Assistant：对话界面、MCP 风格工具注册与 JSON-RPC 连接器、工单上下文查询、相似案例检索、CMDB 查询与可观测信息抽取。技术栈为 Next.js 前端 + Django/DRF 后端 + PostgreSQL（可选 Elasticsearch），通过 Docker Compose 或 Kubernetes 部署，工作流需另行部署 Prefect 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Assistant：对话界面 + MCP 风格工具注册与 JSON-RPC 连接器
- 告警、工单、CMDB、仪表盘、关联检测、工作流编排一体化的 SOC 功能集
- Sigma 规则的 detection-as-code 与规则版本管理
- 提供 /api/v1/ REST API 与 Docker Compose / Kubernetes 部署方式

## 适用场景

- 把告警接告警、工单、资产上下文统一到一个安全运营平台里管理
- 用 AI 助手在工单上下文里做安全分析与相似案例检索
- 用工作流编排对告警和工单做自动化处置
- 部署 Sigma 检测规则并做版本化维护

## 场景标签

`工作流自动化` `AI 助手` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L17: **Argus** is an open-source **AI-native Agentic SOC platform** designed for modern security operations.
> L67: ### AI Features
> L82: 5. Intelligence Layer: AI Assistant offers conversation and tool-call capabilities, exposing MCP-style interfaces.

## 星数曲线

```mermaid
xychart-beta
    title "Sec-Link/Argus-Agentic-SOC-Platform 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1249 --> 1648
    line [1282, 1301, 1319, 1332, 1349, 1356, 1366, 1386, 1410, 1426, 1443, 1459, 1469, 1489, 1522, 1527, 1532, 1539, 1547, 1533, 1542, 1560, 1574, 1580, 1593, 1606, 1615]
```

2026-11-24 1,282 → 2026-12-23 1,615（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a567522226d0` · [字段定义](../../DATASET.md)*
