# richie-rk/rag-app-azure

⭐ 13 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/richie-rk/rag-app-azure) · 个人维护

**面向企业的 Azure 文档问答 RAG 应用，答案带页码引用**

DocChat 是一个部署在 Azure 上的检索增强生成（RAG）Web 应用：管理员上传 PDF/DOCX/PPTX 文档，组织内用户以自然语言提问，获得仅基于已上传文档、带编号页码引用的流式回答。检索通过 Azure AI Search 单次混合查询合并关键词、向量与语义排序；文档经 Azure Durable Functions 管道摄入，支持按页与版面感知两种分块方式。架构为 FastAPI API、React 19 前端、Azure Functions 摄入，配合 Entra ID 单租户 SSO、项目/索引隔离、审计操作 CLI 与 Bicep 基础设施即代码。部署限每实例一个 Entra ID 租户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单次 Azure AI Search 混合查询合并关键词、向量与语义排序
- 编号引用可打开引用页面的 PDF 渲染视图
- Azure Durable Functions 摄入管道，含恶意软件扫描与两种分块策略
- 项目/索引隔离与默认拒绝访问，运维操作经 docchat-ops 审计

## 适用场景

- 企业内部文档库的自然语言问答
- 多个团队各自维护独立文档集合的检索问答
- 要求答案可溯源到具体页面并留存审计记录的组织

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A Retrieval-Augmented Generation (RAG) app built on Azure. Administrators upload documents, and the people of one or
> L16: DocChat is a web application in which the people of one organisation ask questions in plain language and get stream
> L193: Sign in with a Microsoft Entra ID account that holds the `User` or `Admin` app role. An administrator creates a pr

## 星数曲线

```mermaid
xychart-beta
    title "richie-rk/rag-app-azure 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9bbbe4ee3ac6` · [字段定义](../../DATASET.md)*
