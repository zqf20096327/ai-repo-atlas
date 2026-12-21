# liulangjietou/kb-rag

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/liulangjietou/kb-rag) · 个人维护 · 中文 README

**给企业自建知识库的 RAG 系统：解析、混合检索与有据问答**

可自托管的企业知识库与 RAG 系统，覆盖文档入库（文件/网页/S3/OSS/Confluence）、父子切分与多模态索引、BM25+向量混合检索、多库路由与重排、引用返回，并提供应用版本、评测门禁与快照发布回滚。工程由 Java 17/Spring Boot 主服务、Java 与 Python 两套可选解析服务、React 管理台和 Compose 部署模板组成，含 REST/MCP 对外接口、多租户/RBAC、Agent 长期记忆。零 Key 下仍可用 BM25 检索。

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

- BM25+向量混合检索，无嵌入 Key 时可降级为纯 BM25
- Java/Python 两套解析实现共用 HTTP 契约，二选一部署
- 评测门禁、发布快照与回滚的质量回归机制
- REST 与 MCP 对外接入，含多租户/RBAC/文档 ACL

## 适用场景

- 自托管企业内部知识库问答
- 对回答质量做评测门禁与发布回归管理
- 通过 REST/MCP 把知识库接入外部系统
- 为员工应用配置长期记忆与画像

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L18: 可自托管的企业知识库与 RAG 系统，提供文档接入、混合检索、有据问答、评测发布与 Agent 长期记忆。
> L36: |检索与回答|BM25 + 向量、可选图路 / 图片检索、多库路由、融合与重排、引用与诊断、非流式 / SSE 问答|
> L45: |kb-rag-server|Java 17 / Spring Boot 主服务；业务编排、权限、索引、检索与全部模型调用|

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/kb-rag 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-22 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7b584dcab30` · [字段定义](../../DATASET.md)*
