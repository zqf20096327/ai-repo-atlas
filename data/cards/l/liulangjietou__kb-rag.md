# liulangjietou/kb-rag

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/liulangjietou/kb-rag) · 个人维护 · 中文 README

**可自托管企业知识库/RAG系统：文档检索问答与评测发布**

面向企业的自托管知识库与 RAG 系统，由 Java Spring Boot 主服务、Java/Python 双解析服务、React 管理台与部署模板组成。文档来源覆盖文件、聊天记录、网页、S3/OSS/Confluence，经清洗脱敏与父子切分后入 MySQL/MinIO/ES/Qdrant/Neo4j；检索采用 BM25 + 向量混合（可选图路），支持引用标注、评测门禁、快照发布回滚，并提供 REST/MCP 接入与 Agent 长期记忆、多租户/RBAC/文档 ACL。零 Key 模式下仅 BM25 可用，生成回答须配置对话模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 + 向量混合检索，零 Key 时仍可 BM25 检索
- 评测门禁、快照发布与回滚的质量回归闭环
- REST / MCP 对外接入与 Agent 长期记忆
- 多租户 / RBAC / 文档 ACL / SSO / Token 配额

## 适用场景

- 企业内部搭建可自托管的文档问答知识库
- 为员工应用做答案评测门禁与版本快照发布
- 外部系统通过 REST/MCP 调用企业知识检索与问答

## 场景标签

`RAG` `文档问答` `模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: 可自托管的企业知识库与 RAG 系统，提供文档接入、混合检索、有据问答、评测发布与 Agent 长期记忆。
> L36: |检索与回答|BM25 + 向量、可选图路 / 图片检索、多库路由、融合与重排、引用与诊断、非流式 / SSE 问答|
> L45: |kb-rag-server|Java 17 / Spring Boot 主服务；业务编排、权限、索引、检索与全部模型调用|

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/kb-rag 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-23"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-24 26 → 2026-12-23 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6fb90776b993` · [字段定义](../../DATASET.md)*
