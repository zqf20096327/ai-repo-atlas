# amitpuri/agentic-healthcare-ai

⭐ 16 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/amitpuri/agentic-healthcare-ai) · 个人维护

**基于 FHIR 的医疗多 Agent 评估演示系统，面向医疗开发者**

该仓库提供一套医疗 AI Agent 演示方案，包含 CrewAI 与 Autogen 两套多 Agent 后端及 React 前端。系统实现初级保健、心内科、临床药剂、护理协调、急诊分诊五类专科 Agent，通过 FHIR R4 API 读取患者数据，提供综合评估、急诊评估、用药审查三类工作流，并声明包含 HIPAA 合规的加密与访问控制、SMART on FHIR 认证。部署依赖 Docker Compose，需提供 OpenAI API key 与 FHIR 服务器（默认公共 HAPI 测试服务器），自带 Prometheus/Grafana/ELK 监控栈与 Kubernetes 生产部署配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CrewAI 与 Autogen 双框架多 Agent 实现，支持任务序列与多 Agent 会话
- 五个专科医疗 Agent：初级保健、心内、药剂、护理协调、急诊
- FHIR R4 集成与 SMART on FHIR 认证，默认使用公共 HAPI 测试服务器
- Docker Compose 一键部署完整栈（UI、双后端、Postgres、Redis、ELK、Prometheus、Grafana）

## 适用场景

- 作为医疗多 Agent 系统的开发演示参考
- 在测试 FHIR 服务器上模拟综合患者评估与用药审查流程
- 搭建带监控与审计日志的多 Agent 医疗工作流原型

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: This repository contains a comprehensive AI agent solution for healthcare that leverages FHIR (Fast Healthcare Inter
> L13: The system implements specialized medical AI agents that work together to provide comprehensive patient care, clini
> L40: - OpenAI API key

## 星数曲线

```mermaid
xychart-beta
    title "amitpuri/agentic-healthcare-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6e0b9aba98a8` · [字段定义](../../DATASET.md)*
