# tingfeng347/windseek

⭐ 27 · Python · 推送 2026-11-29 · [GitHub](https://github.com/tingfeng347/windseek) · 个人维护 · 中文 README

**面向企业内部资料问答的 FastAPI+Vue3 RAG 平台**

基于 FastAPI 与 Vue 3 的知识与问答工作区，用户维护多知识库、上传 TXT/Markdown/PDF/CSV/DOCX 并向量化，对话中执行 Chroma 向量与 BM25 召回、RRF 融合与 Reranker 重排序的混合检索，流式输出回答并展示工具调用与检索步骤。管理员可配置本地 stdio 与云端 Streamable HTTP 的 MCP 服务，可选接入 Tavily 联网工具。限制：MySQL 需自建数据库与表，无自动建库；知识库按 ID 隔离而非按用户私有；图片分析取决于聊天模型能力；扫描版 PDF 无 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chroma 向量 + BM25 双召回，经 RRF 融合与 Reranker 重排序的混合检索
- 管理员可配置本地 stdio 与云端 Streamable HTTP MCP 服务并枚举工具
- 回答流式输出，检索/工具调用步骤可展开查看输入、结果与耗时
- 含用户/管理员角色体系与会话、登录记录管理

## 适用场景

- 上传产品手册和内部文档，搭建团队资料问答助手
- 管理员配置 MCP 服务，让问答接入外部工具与联网检索
- 用个人知识库持续管理资料并进行对话问答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: windseek 基于 FastAPI 与 Vue 3，支持内部资料问答、产品知识助手和个人知识管理。可以维护知识库、持续对话，并按需要接入本地或云端工具。
> L24: |混合检索|Chroma 向量与 BM25 召回，经 RRF 融合和 Reranker 重排序。按问题选择知识检索、实时工具、系统内查询或直接回答。|

## 星数曲线

```mermaid
xychart-beta
    title "tingfeng347/windseek 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-26"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 27, 27]
```

2026-11-29 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d0f54eafaad` · [字段定义](../../DATASET.md)*
