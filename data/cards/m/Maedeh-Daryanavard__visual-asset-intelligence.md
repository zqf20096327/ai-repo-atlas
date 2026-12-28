# Maedeh-Daryanavard/visual-asset-intelligence

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Maedeh-Daryanavard/visual-asset-intelligence) · 个人维护

**面向图像资产库的多模态检索、推荐与可解释决策平台**

将图像集合转化为可检索的视觉资产：以 DINOv2 与 CLIP 生成嵌入，支持视觉、语义与 RRF 混合检索；提供场景感知美学评分、上下文感知与个性化推荐，并配套精确归因、SHAP、视觉 LIME 与反事实分析等可解释层。服务侧为 FastAPI/Swagger、CLI 与 Streamlit 仪表盘，数据落在 PostgreSQL 与 Qdrant；本地 VLM/LLM（SmolVLM、Qwen2.5-0.5B）默认关闭、需显式启用，助手仅执行七个只读工具且需确认。CPU 可运行，文档检索为 BM25/稠密混合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DINOv2+CLIP 双嵌入与 RRF 混合检索，支持上传图查询
- 场景感知美学模型输出总分、11 属性与 10 场景类别
- 精确排名归因、参考相对 SHAP、固定场景视觉 LIME 与反事实重排
- 本地 SmolVLM 与 Qwen2.5-0.5B CPU 推理，助手默认禁用且仅限只读工具

## 适用场景

- 对自有图像库做自然语言与混合模式检索
- 为图片资产生成带归因解释的个性化推荐
- 在本地 CPU 环境离线提取图像元数据与描述
- 对推荐结果做 what-if 与反事实分析

## 场景标签

`推荐系统` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L5: Visual Asset Intelligence transforms image collections into searchable visual assets by combining pretrained vision 
> L41: |Visual retrieval|DINOv2 ViT-S/14, normalized 384-dimensional embeddings, cosine similarity, indexed and uploaded-i
> L44: |Aesthetic intelligence|Scene-aware multi-task prediction, overall aesthetic score, 11 attributes, 10 scene categor

## 星数曲线

```mermaid
xychart-beta
    title "Maedeh-Daryanavard/visual-asset-intelligence 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `15b78ca53256` · [字段定义](../../DATASET.md)*
