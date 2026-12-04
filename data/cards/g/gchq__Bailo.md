# gchq/Bailo

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/gchq/Bailo) · 组织维护

**机器学习全生命周期管理平台：合规协作共享**

Bailo 是由 GCHQ 发布的机器学习生命周期管理平台，围绕可扩展性、影响力、协作、合规与共享组织模型资产。架构包含 NGINX、Next.js/React 前端、Express 后端、内置 Docker Registry、MongoDB、SeaweedFS（S3）存储，以及由 ClamAV、ModelScan、Trivy 组成的构件扫描组件；提供可插拔的认证、授权、审计与联邦连接器。本地开发通过 Docker Compose 或 Podman 运行，生产部署提供 Helm charts，可选集成 Stroom 做事件日志审计。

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

- 覆盖 ML 模型全生命周期管理与合规共享
- 内置 Docker Registry、MongoDB、S3 兼容存储与构件安全扫描（ClamAV/ModelScan/Trivy）
- 可插拔连接器：认证、授权、审计、扫描与联邦
- 提供 Helm charts 的 Kubernetes 部署与可选 Stroom 事件日志集成

## 适用场景

- 为组织内 ML 模型建立带合规审批的注册与共享平台
- 对上传模型构件做自动安全扫描
- 在 Kubernetes 上自托管模型管理服务
- 对接 Stroom 建立部署审计日志

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: Bailo helps you manage the lifecycle of machine learning to support scalability, impact, collaboration, compliance 
> L11:  Making it easy to compliantly manage the machine learning lifecycle

## 星数曲线

```mermaid
xychart-beta
    title "gchq/Bailo 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-25", "2026-11-28", "2026-12-04"]
    y-axis "stars" 95 --> 103
    line [97, 96, 97, 102, 102]
```

2026-11-01 97 → 2026-12-04 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `72aa2f6c5997` · [字段定义](../../DATASET.md)*
