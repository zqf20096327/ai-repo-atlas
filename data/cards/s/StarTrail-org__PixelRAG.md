# StarTrail-org/PixelRAG

⭐ 11,481 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/StarTrail-org/PixelRAG) · [官网](https://arxiv.org/pdf/2606.28344) · 组织维护

**把网页/PDF渲染成截图做视觉检索的 RAG 工具库**

将网页、PDF、图像渲染为截图分片，用经 LoRA 微调的 Qwen3-VL-Embedding 模型对图像直接嵌入与检索，保留 HTML 解析会丢失的表格、图表与版面结构。提供 pixelshot 渲染 CLI 与 pixelrag 分阶段流水线（chunk/embed/build-index/serve），默认 FAISS 索引并可选 Qdrant 后端，FastAPI 提供 CPU/GPU 搜索 API，另托管 828 万维基百科页面的预建索引。亦可作为 Claude Code 插件让 agent 截图读页面。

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

- 截图分片直接做视觉检索，保留表格/图表/版面
- 分阶段流水线可按 extra 拆分安装（pixelrag[embed]/[index]/[serve]）
- 提供 8.28M 维基百科页面的托管索引与预建 FAISS 索引下载
- Claude Code 插件 pixelbrowse 与 opencode 插件形式发布

## 适用场景

- 让 agent 截图并读取网页中的图表与表格
- 对自己文档（PDF/网页）建立视觉索引并本地检索
- 直接调用托管 API 对维基百科做含图像查询的搜索

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L53: PixelRAG renders documents — web pages, PDFs, images — as screenshots and retrieves over the
> L105: (2) a `Qwen3-VL-Embedding` model, LoRA-fine-tuned on screenshot data, that embeds page images into
> L116: |`pixelrag chunk` · `embed` · `build-index`|Tiles → vectors → FAISS index|`pip install 'pixelrag[embed]'`|

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/PixelRAG 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 11030 --> 11522
    line [11071, 11147, 11156, 11159, 11204, 11292, 11331, 11387, 11431, 11441, 11446, 11461, 11463, 11464, 11468, 11469, 11470, 11473, 11475, 11476, 11477, 11480, 11479, 11481]
```

2026-11-27 11,071 → 2026-12-26 11,481（+410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dbedacf97e5e` · [字段定义](../../DATASET.md)*
