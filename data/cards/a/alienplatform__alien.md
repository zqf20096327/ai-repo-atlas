# alienplatform/alien

⭐ 257 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/alienplatform/alien) · [官网](https://alien.dev) · 组织维护

**面向开发者：在客户云环境中部署并托管软件的数据平面基础设施**

Alien 提供BYOC（bring-your-own-cloud）部署基础设施：产品的部分组件可运行在客户的 AWS/GCP/Azure 账户、Kubernetes 集群或完全离线的环境（数据平面），并通过出站连接与厂商自管的控制平面保持通信，支持自动发布、日志回传与远程命令调用。部署方式分 Push（经云 API）与 Pull（客户侧 Operator）；提供 Helm chart、Terraform 模块与 docker 方式自托管 manager，或使用 alien.dev 托管服务。同一 CLI 支持本地开发与发布，另附 TypeScript/Python/Rust SDK，定义的存储/队列等资源映射到各平台原生服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Push/Pull 两种部署模式，Pull 模式无需任何入站连接
- 气隙环境通过 alien-deploy sync 文件夹同步增量更新与回滚
- 从 stack 定义派生最小权限（provisioning/management/application 三层）
- TypeScript/Python/Rust SDK 资源抽象映射到 S3/GCS/Azure Blob/MinIO 等

## 适用场景

- 向企业客户交付需要部署在其自有 AWS/K8s 环境的软件
- 在无法联网的站点交付并持续更新应用
- 在客户私有网络内运行 AI agent 的工具执行服务
- 查询客户私有数据库而不共享凭证

## 场景标签

 · 领域:云基础设施/部署平台

## 证据(README 行号)

> L9: Some of your product has to run where you don't control the infrastructure: a customer's AWS, Google Cloud or Azure 
> L127: - remote-worker-ts: tool execution inside the customer's cloud for an AI agent

## 星数曲线

```mermaid
xychart-beta
    title "alienplatform/alien 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-23", "2026-12-03", "2026-12-05"]
    y-axis "stars" 249 --> 258
    line [252, 250, 252, 253, 254, 255, 256, 257, 257]
```

2026-11-02 252 → 2026-12-05 257（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `b184c16b7f2e` · [字段定义](../../DATASET.md)*
