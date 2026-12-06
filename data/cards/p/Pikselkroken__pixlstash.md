# Pikselkroken/pixlstash

⭐ 158 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 个人维护

**摄影师与创作者的桌面图库：本地 AI 搜索、标注与整理图片**

面向摄影师和创作者的桌面图像库应用，对大图片集合进行搜索、打标、评分与组织：CLIP 语义搜索、InsightFace 人脸检测识别、多种打标/描述引擎（PixlStash Tagger、WD14、Florence-2、JoyCaption），并通过 ComfyUI 双向集成做图像生成与局部重绘，通过 AI-toolkit 从人物或集合训练 LoRA。所有模型在本机运行，无云端 API；除桌面应用外还维护一个浏览器界面的 headless 服务器形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLIP 语义搜索覆盖全库，图片内文字（文档/收据/截图）也参与检索
- 人脸检测与识别（InsightFace）并按命名人物分组、按相似度排序
- ComfyUI 双向集成：工作流卡片、配方复跑、缺失模型自动替换
- 连接 AI-toolkit 在本地 GPU 上训练 LoRA，带损失曲线与训练集挑选

## 适用场景

- 给数千张照片按内容、人脸和图中文字做语义检索
- 用本地模型批量自动打标并人工复核可疑标签
- 从人物照片集训练 LoRA 并把成品挂回该人物下
- 通过 ComfyUI 工作流生成、重绘和放大图片并保留生成配方

## 场景标签

`图像生成` `语义搜索` `人脸识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L15: generate and edit pictures, and AI-toolkit to train LoRAs. Every model runs on
> L40: - Semantic search with CLIP (OpenCLIP ViT-B-32) across the whole library,
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the
> L68: - **Two-way ComfyUI integration.** Run ComfyUI workflows from PixlStash, or

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 88 --> 164
    line [94, 98, 99, 107, 133, 137, 139, 141, 145, 149, 150, 152, 153, 155, 156, 158, 158]
```

2026-11-06 94 → 2026-12-06 158（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `30035a12df3c` · [字段定义](../../DATASET.md)*
