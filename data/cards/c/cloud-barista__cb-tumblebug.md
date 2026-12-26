# cloud-barista/cb-tumblebug

⭐ 83 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/cloud-barista/cb-tumblebug) · [官网](https://cloud-barista.github.io/cb-tumblebug/) · 组织维护 · 中文 README

**多云基础设施编排系统，含 MCP 自然语言管理**

Cloud-Barista 项目的多云基础设施管理系统，用 Go 编写，提供跨 AWS、Azure、GCP、Alibaba Cloud 等云服务商的资源供给、管理与编排，抽象为统一接口与可视化地图 GUI。核心机制包括加密凭证管理（OpenBao/Vault 兼容）、自动部署、docker compose 或 Helm 部署方式。AI 相关功能：通过 MCP Server 支持以自然语言经由 Claude、VS Code 等助手控制基础设施，并提供 GPU 多云 LLM serving、Hermes Agent 部署等用例指南。README 声明尚未到 1.0，生产使用需谨慎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多云编排：单平台管理 AWS/Azure/GCP/Alibaba 等云资源
- MCP Server 支持自然语言控制基础设施（3 层 FinOps 护栏）
- Helm chart 支持 Kubernetes 部署（Beta）
- 凭证经 OpenBao 加密管理，支持 credentials.yaml 加密流程

## 适用场景

- 在统一平台上供给和管理多个云服务商的资源
- 通过 Claude/VS Code 等 AI 助手以自然语言操作多云基础设施
- 跨云部署 GPU 上的 vLLM/Ollama LLM 服务与基准测试
- 部署跨 AWS/Azure/GCP/OpenStack 的自主 AI agent

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: **CB-Tumblebug (CB-TB)** is an advanced **multi-cloud infrastructure management system** that enables seamless prov
> L31: - **🤖 AI-Powered Management**: NEW! Control infrastructure using natural language via our MCP Server
> L73: - Natural language interface for infrastructure provisioning and management using MCP (Model Context Protocol, Stre

## 星数曲线

```mermaid
xychart-beta
    title "cloud-barista/cb-tumblebug 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 81 --> 84
    line [82, 83, 83]
```

2026-11-27 82 → 2026-12-26 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9cfce983a618` · [字段定义](../../DATASET.md)*
