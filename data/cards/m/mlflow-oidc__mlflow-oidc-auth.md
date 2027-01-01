# mlflow-oidc/mlflow-oidc-auth

⭐ 141 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mlflow-oidc/mlflow-oidc-auth) · [官网](https://mlflow-oidc.github.io/mlflow-oidc-auth/) · 组织维护

**为 MLflow 追踪服务器提供 SSO 登录与细粒度权限控制的插件**

以 MLflow 服务器插件形式安装（--app-name oidc-auth），为 MLflow UI 与 API 提供单点登录（OIDC/SAML 2.0）、SCIM 2.0 用户与组配置、服务账号及按资源的权限管理（READ/USE/EDIT/MANAGE，默认拒绝），支持多租户工作区隔离、管理界面、审计日志、Redis 权限缓存与密钥接入（AWS/Azure/Vault/K8s）。基于 MLflow 官方 basic-auth 插件发展而来，与 MLflow 项目无隶属关系。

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

- 任意 OIDC/SAML 2.0 身份提供商的单点登录，可并配多个
- 实验、模型、prompt、AI Gateway 资源的四级权限与默认拒绝策略
- 共享服务器上的多租户工作区隔离
- SCIM 2.0 目录配置与 Kubernetes/IdP 工作负载身份的程序化访问

## 适用场景

- 企业内部 MLflow 服务器接入公司 SSO 与目录
- 多团队共用一台 MLflow 服务器时做租户隔离
- 自动化流水线以服务账号短时令牌访问 MLflow API

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L6: Authentication and access control for MLflow tracking servers: single sign-on (OIDC, SAML 2.0), SCIM user and group 
> L8: It is an MLflow server plugin, installed as `mlflow-oidc-auth` and started with `--app-name oidc-auth`. The package 
> L20: - **Permissions** (READ, USE, EDIT, MANAGE) on experiments, registered models, prompts, scorers and AI Gateway reso

## 星数曲线

```mermaid
xychart-beta
    title "mlflow-oidc/mlflow-oidc-auth 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-16", "2027-01-01"]
    y-axis "stars" 139 --> 142
    line [141, 140, 141, 141]
```

2026-12-02 141 → 2027-01-01 141（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `312cd44e8114` · [字段定义](../../DATASET.md)*
