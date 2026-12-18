# tingfeng347/windseek

⭐ 27 · Python · 推送 2026-11-29 · [GitHub](https://github.com/tingfeng347/windseek) · 个人维护 · 中文 README

**团队与个人的多知识库 RAG 问答平台**

基于 FastAPI + Vue 3 的自部署知识与问答平台：支持多知识库隔离、Chroma 向量与 BM25 并行检索及 RRF 融合重排序、SSE 流式聊天、附件分析、账号权限与管理员用户管理，并可通过 MCP 配置本地 stdio 或云端 HTTP 工具服务。面向内部资料问答、产品知识助手与个人知识管理场景，知识内容可按业务替换。默认调用远程 OpenAI 兼容模型 API，本地无需 GPU，但需自行准备 MySQL 数据库与各服务密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chroma 向量召回与 BM25 并行检索，RRF 融合与异步 Reranker 重排序
- 管理员可配置本地 stdio / 云端 Streamable HTTP 的 MCP 服务并检测连接
- 多知识库按 ID 隔离文件、向量索引与 MD5 记录，会话绑定知识库
- 展示工具调用、检索与重排序步骤的输入、结果和耗时

## 适用场景

- 为公司内部资料搭建问答助手
- 做产品文档知识库供客户或同事查询
- 管理个人知识资料并对话式检索
- 接入 MCP 工具扩展聊天能力

## 场景标签

`RAG` `知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: windseek 是基于 **FastAPI + Vue 3** 的知识与问答平台，集成多知识库、混合检索 RAG、流式聊天、附件分析和可配置 MCP 服务。可以用于内部资料问答、产品知识助手和个人知识管理；知识内容可按自己的业务替
> L20: |混合检索 RAG|Chroma 向量召回与 BM25 并行检索，RRF 融合、异步 Reranker 重排序；BM25 索引缓存与变更失效|
> L88: |Agent|LangChain、LangGraph、LangChain MCP Adapters|

## 星数曲线

```mermaid
xychart-beta
    title "tingfeng347/windseek 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 27, 27]
```

2026-11-29 27 → 2026-12-18 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `308150268036` · [字段定义](../../DATASET.md)*
