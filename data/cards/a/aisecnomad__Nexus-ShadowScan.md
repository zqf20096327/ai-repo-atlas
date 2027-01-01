# aisecnomad/Nexus-ShadowScan

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/aisecnomad/Nexus-ShadowScan) · [官网](https://medium.com/@EmmanuelDahunsi) · 组织维护

**扫描九类环境中影子 AI agent 证据并与已批准清单对账的安全审计工具**

面向组织安全审计的 CLI 工具，扫描代码仓库、身份提供方、LLM 网关日志、低代码平台、SaaS、云账号、终端、网络日志与运行进程九类表面，用 38 个连接器和 233 条签名（1133 个信号）识别 AI agent 证据，归一为带证据的发现模型，做自主性分级（L0-L5）、0-100 风险评分，并与用户提供的已批准 agent 清单（Agent Capability Cards、agents.yaml、CSV、AgentBOM）做对账。检测知识主要存于 YAML 签名包，识别新产品通常是数据变更；收集与分析 fail-closed，LLM 分级为可选项且不改变评分。支持 8 种输出格式与 CI/CD 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个连接器覆盖 9 类表面，28 个支持活体采集，其余读取离线导出
- 发现与已批准 agent 清单对账，输出 shadow: true/false 判定
- 233 条签名/1133 个信号，检测知识存于 YAML 签名包
- 8 种报告格式（table/json/sarif/csv/markdown/html/cyclonedx/ocsf）与确定性退出码

## 适用场景

- 排查组织内未经审批部署的 AI agent 与 MCP 服务器
- 将扫描发现与已批准 agent 清单对账用于合规审计
- 在 CI/CD 中做 SARIF 上传与漂移门禁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10:  Discover evidence of shadow AI agents across your organization and reconcile it against your inventory of approved
> L121:  Data flow of one scan: trusted operator inputs (signature packs, configuration, your inventory of approved agents
> L126: findings ─► merge ─► correlate across surfaces ─► reconcile with inventory

## 星数曲线

```mermaid
xychart-beta
    title "aisecnomad/Nexus-ShadowScan 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-03 19 → 2027-01-01 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b833a5af6ece` · [字段定义](../../DATASET.md)*
