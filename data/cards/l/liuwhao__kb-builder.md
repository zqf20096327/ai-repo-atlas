# liuwhao/kb-builder

⭐ 4 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/liuwhao/kb-builder) · 个人维护 · 中文 README

**给知识库运营者批量导入文档并核对检索出处的工具**

KB Builder 提供桌面工作台和 Python 命令行，把本地文件夹中的 Excel、CSV、PDF、DOCX 等资料预处理后批量写入 RAGFlow、Dify、WeKnora、FastGPT 或直连 PostgreSQL/pgvector、Elasticsearch、OpenSearch、Qdrant、Milvus、ChromaDB。入库前可按工作表预览分块结果，入库后用已知答案的问题核对命中片段的原文、来源与排名，并支持变更对比的增量导入与上传中断续查。平台目标需提供服务地址与密钥，直连目标需自备嵌入服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量导入 10 个目标：4 个知识库平台与 6 种数据库/搜索引擎
- 按 Excel 工作表逐张判断并生成分块预览报告，无需模型或 API 密钥即可离线运行
- 入库后按预期来源核对命中片段的原文与排名（Hit@3/MRR@3）
- 按目标对比版本做增量导入，直连存储可复用相同正文的向量

## 适用场景

- 把文件夹里的手册、报表批量导入 RAGFlow 或 Dify 等平台
- 入库后用实际问题检查检索片段能否回答并追到原表
- 文档改动后只导入修改过的文件以减少重复计算
- 自建 RAG 应用时用 manifest 清单关联片段与工作表

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L16: KB Builder 提供桌面工作台和 Python 命令行。你可以先在本地预览每张表的处理结果，再批量导入 RAGFlow、Dify 等平台，或用自己的嵌入模型写入 PostgreSQL、Elasticsearch 等存储。入库
> L56: **已有知识库平台**　选择 RAGFlow、Dify Classic、WeKnora 或 FastGPT，填写服务地址和密钥，点「选择已有…」。平台负责解析、向量化和索引，工作台记录每份文件的处理状态。

## 星数曲线

```mermaid
xychart-beta
    title "liuwhao/kb-builder 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-19 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `149c22aa1007` · [字段定义](../../DATASET.md)*
