# pinecone-io/terraform-provider-pinecone

⭐ 32 · Go · MPL-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/pinecone-io/terraform-provider-pinecone) · 组织维护

**用 Terraform 管理 Pinecone 向量数据库资源的官方 Provider**

Pinecone 官方发布的 Terraform Provider，使 Terraform 能够以基础设施即代码方式管理 Pinecone 资源，覆盖索引、集合、项目、API 密钥、服务账号、用户、邀请与角色绑定。支持普通操作（API Key 认证）与管理操作（Client ID/Secret 认证）两种凭据方式；索引定义提供 schema 与 spec 两种风格，支持文档索引、集成嵌入、Serverless/BYOC 索引、读写容量配置及现有索引导入。通过官方 Terraform Registry 自动安装，也提供各平台二进制下载。要求 Terraform >= v1.4.6。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 IaC 方式管理索引、集合、项目、API 密钥、用户与角色绑定
- API Key 与 Admin（Client ID/Secret）双认证路径，支持环境变量配置
- 文档索引 schema 风格与集成嵌入（dense/sparse 模型托管嵌入）
- 支持 Serverless/BYOC 索引、读取容量配置与 terraform import

## 适用场景

- 在 Terraform 配置中声明并自动化管理团队的 Pinecone 项目与索引
- 为不同环境/应用批量自动创建带角色的 API 密钥
- 将既有 Pinecone 索引导入 Terraform 状态统一纳管

## 场景标签

 · 领域:基础设施即代码/云资源管理

## 证据(README 行号)

> L12: The Terraform Provider for Pinecone allows Terraform to manage Pinecone resources: indexes, collections, projects, 
> L26: registry](https://registry.terraform.io/providers/pinecone-io/pinecone/latest).

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/terraform-provider-pinecone 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-11 32 → 2026-12-10 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1956acf752e1` · [字段定义](../../DATASET.md)*
