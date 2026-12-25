# obot-platform/obot

⭐ 1,307 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/obot-platform/obot) · [官网](https://obot.ai) · 组织维护

**企业级 AI 治理平台：统一管理 MCP 服务器、模型接入与审计**

Obot 是面向组织的开源 AI 治理平台，提供连接 AI 客户端到模型与工具的共享基础设施。核心组件包括 MCP Gateway（经 vMCP 统一暴露受控 MCP 服务器）、LLM Gateway（以 provider 兼容端点接入 OpenAI/Anthropic/Bedrock 等）、托管 MCP 服务器（Docker/Kubernetes 隔离运行）、MCP 与 Skills 注册表、Obot CLI/Skill、Obot Sentry（设备端 AI 活动扫描与策略执行）以及身份访问控制与关联审计日志。本地评估以 Docker 运行，生产推荐 Kubernetes 部署；不要求组织统一使用单一 AI 客户端或模型供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP Gateway：vMCP 虚拟服务器、MCP 隧道、工具搜索与请求过滤
- LLM Gateway：provider 兼容端点、模型访问策略、token 用量与成本记录
- MCP/Skills 注册表：Git 支持的策展目录与标准 MCP Registry API
- Obot Sentry：设备端 AI 客户端盘点与工具调用 allowlist 执行

## 适用场景

- 为组织提供统一的 MCP 服务器分发、凭证与访问管控入口
- 集中管理模型供应商凭证并按用户限制可调用的模型
- 审计跨 MCP 服务器、LLM 网关、托管负载与用户设备的 AI 活动
- 在受管设备上执行 AI 工具调用白名单策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Obot is an open-source platform for organizations to manage, secure, and govern their AI ecosystems. It provides sha
> L17: - MCP and LLM gateways for controlled access to MCP servers and model providers.
> L44: - Connect external AI clients to OpenAI, Anthropic, Amazon Bedrock, Azure, and Generic Responses Compatible provide

## 星数曲线

```mermaid
xychart-beta
    title "obot-platform/obot 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1212 --> 1315
    line [1220, 1222, 1225, 1228, 1229, 1234, 1238, 1241, 1247, 1252, 1254, 1260, 1264, 1270, 1273, 1274, 1276, 1277, 1281, 1288, 1293, 1294, 1296, 1301, 1302, 1307, 1307]
```

2026-11-26 1,220 → 2026-12-25 1,307（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d87e42b2ad9d` · [字段定义](../../DATASET.md)*
