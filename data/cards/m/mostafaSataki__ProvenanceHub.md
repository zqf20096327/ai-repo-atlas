# mostafaSataki/ProvenanceHub

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mostafaSataki/ProvenanceHub) · 个人维护

**自托管气隙环境的企业 AI 治理平台**

面向需要在隔离网络中管理模型与数据集的企业：提供官方模型注册表（SHA-256 校验、Model Card、生命周期状态流转）、基于 lakeFS 与 RustFS 的类 Git 数据集版本化、MLflow 训练实验跟踪与质量门阈值检查、确定性溯源 DAG 及 CycloneDX ML-BOM/Mermaid 导出、审批工作流与 RBAC 审计日志。平台含 React 控制台、FastAPI 后端、内置 MCP 服务器与 stdio 桥，支持 Docker Compose 与 Helm/Kubernetes 部署。无 PostgreSQL 时回退 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型注册表：SHA-256 校验、Model Card、生命周期状态流转
- lakeFS+RustFS 数据集分支与不可变提交
- 确定性溯源 DAG，导出 CycloneDX 1.5 ML-BOM 与 Mermaid
- 内置 MCP 服务器（HTTP 与 stdio 桥）供 AI Agent 接入

## 适用场景

- 在气隙内网环境管理模型版本与数据集谱系
- 为模型发布设置质量门与审批工作流
- 通过 CLI 在 CI/CD 中校验产物与审批门
- 让 AI Agent 通过 MCP 读取治理元数据

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L10: **ProvenanceHub** is a self-hosted, air-gapped enterprise AI governance platform for managing models, training runs
> L20: - **Model Context Protocol (MCP):** Built-in Streamable HTTP MCP server (`/api/v1/mcp`) and local `stdio` SDK bridg

## 星数曲线

```mermaid
xychart-beta
    title "mostafaSataki/ProvenanceHub 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `90b879023a7d` · [字段定义](../../DATASET.md)*
