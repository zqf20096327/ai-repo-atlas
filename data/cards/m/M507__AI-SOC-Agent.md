# M507/AI-SOC-Agent

⭐ 82 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/M507/AI-SOC-Agent) · 个人维护

**面向 SOC 团队的安全调查 AI 平台，经 MCP 暴露工具**

SamiGPT 是一个安全调查与事件响应平台，作为 MCP 服务器将案件管理、SIEM 检索、EDR 响应、威胁情报富化、NetBox 资产查询等能力封装为工具，供 AI agent 与 LLM 工具调用。内置按 SOC 分层（SOC1 分诊、SOC2 深度调查）组织的 agent 档案与 runbook 工作流，并对接 TheHive/IRIS、Elastic、OpenCTI 等平台。提供 Docker Compose 引导式部署与 systemd 生产服务两种运行方式；官方使用路径为接入 Open WebUI，LLM 提供方可自行配置。项目自述处于活跃开发期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器形式暴露安全调查/响应工具（health/tools/JSON-RPC 端点）
- SOC1 分诊与 SOC2 调查的分层 agent 档案与结构化工作流
- 厂商中立 API 层：可替换对接案件管理、SIEM、EDR、威胁情报、DCIM/IPAM
- Detection as Code：在控制台起草并同步 Elastic/Kibana 检测规则

## 适用场景

- 对安全告警做自动分诊、富化并判定误报
- SOC2 分析师开展关联调查与案件分析
- 将自家 LLM 工具通过 MCP 接入安全运营流程
- 从控制台起草、评审并下发检测规则

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L97: SamiGPT acts as an MCP server that exposes security investigation and response capabilities as tools that can be us
> L105: The platform enables automated triage, investigation, correlation, and response workflows through intelligent agen
> L164: The **official, supported way** to use SamiGPT's tools is to connect them to

## 星数曲线

```mermaid
xychart-beta
    title "M507/AI-SOC-Agent 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 84
    line [56, 57, 67, 75, 77, 79, 78, 79, 80, 81, 82, 82]
```

2026-12-02 56 → 2027-01-01 82（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8e70a6388e5f` · [字段定义](../../DATASET.md)*
