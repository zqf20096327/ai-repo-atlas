# StarTrail-org/PixelRAG

⭐ 11,482 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/StarTrail-org/PixelRAG) · [官网](https://arxiv.org/pdf/2606.28344) · 组织维护

**像素级视觉 RAG：用截图而非文本解析检索网页与文档**

研究项目（Berkeley SkyLab/BAIR/NLP 合作）的开源实现：将网页、PDF、图片渲染为截图分块，用 LoRA 微调的 Qwen3-VL-Embedding 模型嵌入图像并建立 FAISS 索引，直接在图像上做检索，保留表格、图表与版式信息。提供 pixelshot 渲染 CLI、分阶段 pipeline（chunk/embed/index/serve）、8.28M Wikipedia 预建索引的托管 API、Docker 部署与 Claude Code/opencode 插件。PDF 渲染依赖 poppler；训练为独立 uv 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档渲染为截图分块后直接图像检索，保留表格/图表/版式
- LoRA 微调的 Qwen3-VL-Embedding-2B 适配器与训练集公开发布
- 托管 API 提供预建的 8.28M Wikipedia 页面索引，支持以图搜图
- 提供 Claude Code 插件（pixelbrowse）与 opencode npm 包

## 适用场景

- 对含表格图表的网页/PDF 做视觉检索问答
- 让 Claude 等编码 agent 截图读取网页而非解析 HTML
- 本地自建文档的视觉搜索索引并提供 FastAPI 服务

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L53: PixelRAG renders documents — web pages, PDFs, images — as screenshots and retrieves over the
> L104: Two pieces make this work: (1) rendering documents to images instead of parsing them to text, and
> L105: (2) a `Qwen3-VL-Embedding` model, LoRA-fine-tuned on screenshot data, that embeds page images into

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/PixelRAG 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11114 --> 11515
    line [11147, 11156, 11159, 11204, 11292, 11331, 11387, 11431, 11441, 11446, 11461, 11463, 11464, 11468, 11469, 11470, 11473, 11475, 11476, 11477, 11480, 11479, 11481, 11482]
```

2026-11-28 11,147 → 2026-12-27 11,482（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cbf28a2e275d` · [字段定义](../../DATASET.md)*
