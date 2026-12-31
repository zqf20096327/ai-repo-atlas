# jamalshahverdiev/terraform-provider-mlflow

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/jamalshahverdiev/terraform-provider-mlflow) · [官网](https://registry.terraform.io/providers/jamalshahverdiev/mlflow/latest) · 个人维护

**用 Terraform/OpenTofu 以代码方式管理自托管 MLflow 资源**

面向自托管 MLflow 服务器的 Terraform 与 OpenTofu provider：将实验、注册模型及别名、webhook、AI Gateway 的密钥/模型定义/端点/预算策略，以及工作区、用户、角色与权限纳入代码管理，支持全部托管对象的导入。需 MLflow 3.14.0 及以上服务器，每日对照最新 MLflow 版本比对所调用路由；敏感值不入 plan 与 state。经 Terraform Registry 与 OpenTofu Registry 安装，声明为独立项目、与 MLflow 官方无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以代码管理实验、注册模型、webhook、工作区与权限等 16 类资源
- 覆盖 MLflow AI Gateway 的密钥、模型定义、端点与预算策略
- 所有托管对象支持导入，含数据源（data source）
- 对 MLflow 3.14.0/3.15.2/3.18.1 真实服务器做兼容测试

## 适用场景

- 把自托管 MLflow 的实验与注册模型纳入基础设施即代码流程
- 用 Terraform 声明式管理 AI Gateway 端点与预算策略
- 以代码方式管理 MLflow 的用户、角色与权限

## 场景标签

 · 领域:MLOps/基础设施即代码

## 证据(README 行号)

> L3: A Terraform and OpenTofu provider for an MLflow server that you run yourself:
> L5: definitions, endpoints and budget policies of the AI Gateway, and workspaces,
> L44: |Endpoints of the AI Gateway|`mlflow_gateway_endpoint`|`mlflow_gateway_endpoint`|

## 星数曲线

```mermaid
xychart-beta
    title "jamalshahverdiev/terraform-provider-mlflow 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9ee12ce3a21b` · [字段定义](../../DATASET.md)*
