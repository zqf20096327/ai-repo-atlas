# smclab/openk9

⭐ 51 · Java · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/smclab/openk9) · [官网](https://www.openk9.io) · 组织维护

**企业级认知搜索引擎：用机器学习富化非结构化数据供检索**

OpenK9 是一个开源的认知搜索引擎，采用可扩展架构，通过机器学习对非结构化数据进行富化（enrich），用于构建企业搜索体验。通过 Docker Compose 一键启动核心栈（PostgreSQL、OpenSearch、RabbitMQ、API 网关、后端服务、前端、Caddy），提供 Admin UI、Tenant UI 与搜索界面；可选 profile 增加 Tika/Docling/S3 连接器的文件处理、RAG/Embedding/Talk-To 对话搜索、Keycloak OAuth2 身份认证。生产部署建议使用 Kubernetes/OpenShift 上的 Helm Charts，源码构建经 k9.sh 脚本封装 Maven/Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Compose 一键启动核心栈，含 Admin/Tenant/Search 三个界面
- 可选 gen-ai profile 提供 RAG 模块、Embedding 模块与 Talk-To 对话搜索
- 可选 file-handling profile 提供 Tika、Docling Processor、S3 Connector
- k9.sh 脚本封装 Maven/Docker 源码构建并提供环境检查

## 适用场景

- 企业内部搭建非结构化数据的搜索服务
- 在搜索之上增加对话式（RAG）检索能力
- 需要多租户管理与 OAuth2 认证的企业搜索部署

## 场景标签

`RAG` `语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: OpenK9 is a new Cognitive Search Engine that allows you to build next generation search experiences. It employs a sc
> L40: |`gen-ai`|`compose-with-gen-ai.yaml`|RAG module, Embedding module, Talk-To chat|
> L94: |`core` (default)|PostgreSQL, OpenSearch, RabbitMQ, API Gateway, Datasource, Tenant Manager, Ingestion, Searcher, f

## 星数曲线

```mermaid
xychart-beta
    title "smclab/openk9 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-02 51 → 2026-12-05 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c22e95a6c6e7` · [字段定义](../../DATASET.md)*
