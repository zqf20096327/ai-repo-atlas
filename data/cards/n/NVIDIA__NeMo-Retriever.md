# NVIDIA/NeMo-Retriever

⭐ 3,175 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/NVIDIA/NeMo-Retriever) · [官网](https://nvidia.github.io/NeMo-Retriever/) · 组织维护

**面向 RAG 的文档内容与元数据提取微服务框架**

NVIDIA 的文档内容与元数据提取框架：将文档按页并行拆分，分类其中的文本、表格、图表与信息图，经 OCR 语境化后输出结构化 JSON，并计算嵌入存入 LanceDB。既可对接 NVIDIA NIM 微服务，也可在小规模场景（少于 100 个 PDF）下使用 HuggingFace 模型在本地 GPU 运行。生产部署通过 Kubernetes + Helm，小规模用 PyPI 安装的 Python 库，提取结果可直接接入 llama-index 或 langchain 检索管线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行化的文档拆分、元素分类与 OCR 语境化，输出 JSON schema
- 提取内容嵌入计算与 LanceDB 存储
- 支持 HTTP/HTTPS URL 拉取，含超时、重定向与并发配置
- 提供 Retriever 接口用 LLM 对已摄入内容生成回答

## 适用场景

- 批量提取 PDF 中的文本、表格与图表供下游生成式应用使用
- 为 RAG 系统构建文档摄入与嵌入管线
- 在 Kubernetes 上部署生产级文档提取服务

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: NeMo Retriever Library is a scalable, performance-oriented framework for document content and metadata extraction. I
> L14: NeMo Retriever Library enables parallelization of splitting documents into pages where artifacts are classified (su

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Retriever 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2999 --> 3191
    line [3015, 3016, 3017, 3016, 3018, 3020, 3021, 3022, 3021, 3023, 3026, 3027, 3116, 3157, 3175, 3175]
```

2026-12-03 3,015 → 2027-01-02 3,175（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a6dd96da8d93` · [字段定义](../../DATASET.md)*
