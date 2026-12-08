# StarTrail-org/PixelRAG

⭐ 11,446 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/StarTrail-org/PixelRAG) · [官网](https://arxiv.org/pdf/2606.28344) · 组织维护

**像素级截图检索的 RAG 工具：按页面外观检索文档**

PixelRAG 将网页、PDF、图片渲染为截图瓦片，直接在图像上做检索，保留 HTML 解析会丢失的表格、图表与版式。核心包括 pixelshot 渲染 CLI 与 LoRA 微调的 Qwen3-VL-Embedding 嵌入模型；以 Python 包发布，含 chunk/embed/build-index/serve 等分阶段命令，向量索引默认 FAISS、可选 Qdrant 后端，并提供托管索引 API（8.28M Wikipedia 页面）。另作为 Claude Code 插件让 agent 截图阅读网页。训练为独立的 uv 子项目，Linux（CUDA）与 macOS（Apple Silicon）可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 渲染文档为截图瓦片并在图像上直接检索，保留表格/图表/版式
- pixelshot CLI 可作为 Claude Code 插件让 agent 截图阅读网页
- 分阶段流水线（chunk/embed/build-index/serve），FAISS 默认、Qdrant 可选
- 提供 8.28M Wikipedia 页面的预建托管索引与 Hugging Face 索引下载

## 适用场景

- 对含复杂表格图表的网页/PDF 建立可检索索引
- 让 Claude 等 agent 截图并阅读网页内容
- 本地或托管 API 提供视觉搜索服务

## 场景标签

`RAG` `多模态` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L53: PixelRAG renders documents — web pages, PDFs, images — as screenshots and retrieves over the
> L105: (2) a `Qwen3-VL-Embedding` model, LoRA-fine-tuned on screenshot data, that embeds page images into

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/PixelRAG 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10812 --> 11498
    line [10869, 10888, 10910, 10913, 10932, 10941, 10946, 10951, 10962, 10966, 10969, 10971, 10978, 10976, 10977, 10978, 11071, 11147, 11156, 11159, 11204, 11292, 11331, 11387, 11431, 11441, 11441]
```

2026-11-08 10,869 → 2026-12-08 11,441（+572）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `240633ce83e5` · [字段定义](../../DATASET.md)*
