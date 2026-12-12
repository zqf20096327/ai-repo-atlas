# cloud-barista/cb-tumblebug

⭐ 82 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/cloud-barista/cb-tumblebug) · [官网](https://cloud-barista.github.io/cb-tumblebug/) · 组织维护

**多云基础设施统一管理与编排系统**

Cloud-Barista 项目的多云基础设施管理系统，通过统一接口在 AWS、Azure、GCP、阿里云等多个云服务商上供给、管理与编排资源。核心机制包括多云编排、资源自动供给、凭据加密管理（OpenBao 密钥管理）、可视化基础设施地图。通过 Docker Compose 启动含 API 服务器、CB-Spider、ETCD、PostgreSQL、Traefik 等组件栈，并提供 MCP Server 以自然语言管理基础设施；另支持 Helm 在 Kubernetes 上部署（Beta）。README 注明项目未达 1.0，功能尚未稳定，不建议贸然用于生产。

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

- 多云编排：单一平台管理 AWS/Azure/GCP/阿里云等
- MCP Server 支持通过 Claude、VS Code 等 AI 助手以自然语言管理基础设施
- 凭据混合加密存储，OpenBao 管理 CSP 凭据
- Docker Compose 一键启动全组件栈，支持 Helm/Kubernetes 部署（Beta）

## 适用场景

- 跨多个云服务商统一供给和管理基础设施
- 通过 AI 助手用自然语言操作多云资源
- 跨云部署 GPU 实例运行 AI/ML 工作负载

## 场景标签

 · 领域:云计算/多云基础设施管理

## 证据(README 行号)

> L23: **CB-Tumblebug (CB-TB)** is an advanced **multi-cloud infrastructure management system** that enables seamless prov
> L31: - **🤖 AI-Powered Management**: NEW! Control infrastructure using natural language via our MCP Server
> L66: - Control CB-Tumblebug through AI assistants like Claude and VS Code

## 星数曲线

```mermaid
xychart-beta
    title "cloud-barista/cb-tumblebug 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 81 --> 83
    line [82, 82]
```

2026-11-13 82 → 2026-12-12 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `070a758e3f48` · [字段定义](../../DATASET.md)*
