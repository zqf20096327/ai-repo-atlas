# harn3ss/open-infra

⭐ 16 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/harn3ss/open-infra) · 个人维护

**自托管 AWS 兼容云平台：在自己硬件上提供 AWS 式服务面**

一个运行在自有硬件上的自托管云平台，对外同时提供两种使用面：一是通过环境变量将现有 AWS CLI、SDK、Terraform、CloudFormation 指向内置 shim，以 SigV4 认证按 AWS 协议响应（S3、RDS、DynamoDB、Lambda、IAM 等 25+ 服务，未经适配的服务返回 501）；二是编写 infra.yaml 由 GitOps（k3s + Argo CD）调和出应用、数据库、存储、队列等资源。底层复用 MinIO、CloudNativePG、Knative 等项目，安全控制以 NIST SP 800-53 为目标，部分能力标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AWS shim 以 SigV4 认证响应未修改的 AWS CLI/SDK/Terraform/CloudFormation
- infra.yaml 声明式 GitOps，无需手写 Kubernetes
- 支持 GPU 推理（kind: Model，基于 Ollama）与训练任务等 25+ 服务映射
- 以 NIST SP 800-53 控制族为设计目标，附审计日志与控制台

## 适用场景

- 学校、医院、政府等需将数据留在自有边界的机构搭建云式基础设施
- 用现有 AWS 工具链管理自有服务器上的资源
- 在本地硬件上运行托管数据库、对象存储与队列
- 以 Terraform 将平台资源纳入更广泛的 IaC 资产管理

## 场景标签

 · 领域:云基础设施/自托管平台

## 证据(README 行号)

> L7: > A **self-hosted cloud that speaks AWS**, running entirely inside your own trust boundary.
> L95: |Bedrock|managed inference (`kind: Model`)|Ollama on GPU + NVIDIA device plugin|
> L129: **Hardware.** One or more Linux boxes (**amd64**). A single box runs everything in `dev` mode; **3+

## 星数曲线

```mermaid
xychart-beta
    title "harn3ss/open-infra 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `498056c6b775` · [字段定义](../../DATASET.md)*
