# Pikselkroken/pixlstash

⭐ 168 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 个人维护

**面向摄影师与创作者的本地 AI 图片库：检索、打标与整理**

PixlStash 是一款桌面图片库应用，对大型图片集合进行搜索、打标、评分和整理。AI 部分包括基于 CLIP 的语义搜索（可匹配图中文字）、InsightFace 人脸识别分组、多种打标/描述引擎（WD14、Florence-2、JoyCaption 等）、异常与质量评分、目标检测分割。通过与 ComfyUI 双向集成运行生图与修图工作流，并用 AI-toolkit 在本地 GPU 上训练 LoRA。所有模型在本机运行，无云 API；另有带完整浏览器界面的 headless 服务器形态。安装走官网安装页，提供在线 Demo。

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

- CLIP 语义搜索覆盖全库，含文档/截图中的文字匹配
- InsightFace 人脸检测识别并按人物分组，支持以脸搜索
- 打标引擎可选：PixlStash Tagger、WD14、Florence-2、JoyCaption
- 与 ComfyUI 双向集成、AI-toolkit 本地 LoRA 训练与训练运行页面

## 适用场景

- 整理大量照片素材，按内容、人脸或图中文字检索
- 用本地模型批量给图片打标签和描述并人工复核
- 把生成的图片连同工作流配方一起归档管理
- 从人物或图片集出发训练 LoRA 并跟踪训练进度

## 场景标签

`图像生成` `语义搜索` `人脸识别` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L15: generate and edit pictures, and AI-toolkit to train LoRAs. Every model runs on
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 137 --> 170
    line [139, 141, 145, 149, 150, 152, 153, 155, 156, 158, 160, 162, 163, 165, 166, 168]
```

2026-11-20 139 → 2026-12-19 168（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `516bed4fa35a` · [字段定义](../../DATASET.md)*
