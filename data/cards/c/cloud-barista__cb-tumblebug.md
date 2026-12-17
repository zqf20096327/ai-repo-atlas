# cloud-barista/cb-tumblebug

⭐ 82 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/cloud-barista/cb-tumblebug) · [官网](https://cloud-barista.github.io/cb-tumblebug/) · 组织维护

**多云基础设施编排系统：统一管理多家云资源并提供自然语言操作接口**

Cloud-Barista 项目下的多云基础设施管理系统，通过 CB-Spider 云 API 控制器对接 AWS、Azure、GCP、阿里巴巴云等，提供资源开通、编排、加密凭据管理（OpenBao）、可视化地图界面与自动化部署推荐。部署方式以 Docker Compose 为主，另提供 Kubernetes Helm chart（Beta）。AI 部分为可选启用的 MCP Server，允许通过 Claude、VS Code 等助手以自然语言操作基础设施。项目未到 1.0，官方声明功能尚不稳定。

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

- 统一界面编排 AWS/Azure/GCP/阿里巴巴云等多云资源
- MCP Server 支持通过 AI 助手以自然语言管理基础设施
- 跨多云部署 GPU 实例用于 LLM/ML 工作负载的脚本示例
- 凭据混合加密与 OpenBao 密钥管理

## 适用场景

- 在多家云服务商之间统一开通和管理基础设施
- 通过 Claude 或 VS Code 用自然语言执行云资源操作
- 在多个云上并行部署 GPU 实例运行 LLM

## 场景标签

 · 领域:云计算/多云管理

## 证据(README 行号)

> L23: **CB-Tumblebug (CB-TB)** is an advanced **multi-cloud infrastructure management system** that enables seamless prov
> L31: - **🤖 AI-Powered Management**: NEW! Control infrastructure using natural language via our MCP Server
> L66: - Control CB-Tumblebug through AI assistants like Claude and VS Code
> L67: - Natural language interface for infrastructure provisioning and management using MCP (Model Context Protocol)

## 星数曲线

```mermaid
xychart-beta
    title "cloud-barista/cb-tumblebug 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 81 --> 83
    line [82, 82]
```

2026-11-18 82 → 2026-12-17 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b53377639bde` · [字段定义](../../DATASET.md)*
