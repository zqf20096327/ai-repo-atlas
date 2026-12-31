# ncoevoet/facet

⭐ 478 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ncoevoet/facet) · [官网](https://ncoevoet.github.io/facet/) · 组织维护 · 中文 README

**本地照片评分选片与图库引擎：人脸识别与语义检索，全程离线**

Facet 是运行在本机的照片分析与选片引擎：对每张照片按审美、构图、人脸清晰度等 9 个维度评分，支持 30+ 内容类别加权；提供连拍检测、闭眼标记、相似照片分组与一键自动选片，并带网页图库（过滤、语义搜索、时间线、地图、胶囊幻灯片）。人脸自动聚类管理、AI 生成标签与 VLM 评分点评。Python + FastAPI 后端配 Angular 前端，全部本地运行，无需云、账户或 API key；高级 VLM 功能可指向远程 Ollama 或 OpenAI 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 维度评分（审美/构图/人脸/锐度等）与 30+ 类别加权
- 连拍、闭眼、重复检测与带 dry-run 预览的自动选片
- 人脸识别聚类与自然语言语义搜索
- CPU 可运行，GPU 自动检测，支持最高 24 GB VRAM 模型

## 适用场景

- 从大量本地照片中挑选最佳shot并剔除连拍和近重复
- 本地人脸聚类整理图库并按人物浏览
- 用自然语言搜索照片（如“海滩上的日落”）
- 通过共享链接向客户交付选片并收集标注

## 场景标签

`语义搜索` `人脸识别` `图像视频处理` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L5: Facet is a local photo-analysis and culling engine. It scores each image across 9 dimensions — from aesthetic qualit
> L27: Each photo is scored across 9 dimensions: aesthetic quality, composition, face quality, eye sharpness, technical sh
> L56: - **Semantic search** — type a natural-language query like "sunset on the beach" and find matching photos via embed

## 星数曲线

```mermaid
xychart-beta
    title "ncoevoet/facet 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 408 --> 484
    line [414, 416, 417, 421, 425, 429, 432, 434, 436, 440, 443, 445, 447, 449, 453, 457, 458, 460, 461, 463, 465, 468, 470, 471, 472, 478]
```

2026-12-01 414 → 2026-12-31 478（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ba1027d34d9f` · [字段定义](../../DATASET.md)*
