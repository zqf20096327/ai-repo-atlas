# Pikselkroken/pixlstash

⭐ 165 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 个人维护

**摄影师的本地图片库：AI 搜索、打标与组织大图集**

面向摄影师与创作者的桌面图片库，对大图片集进行搜索、打标、评分与组织。本地运行 CLIP 语义搜索（含图中文字）、InsightFace 人脸识别分组、多种 tagger/captioner 引擎（WD14、Florence-2、JoyCaption）打标，并提供标签复核队列与异常检测。双向集成 ComfyUI 运行工作流与局部重绘，接入 AI-toolkit 从人物/集合训练 LoRA。所有模型在本机运行，无云 API。以桌面应用为主，另有浏览器界面的 headless server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLIP 语义搜索覆盖全库，含文档/截图中的文字
- InsightFace 人脸检测识别，按人分组并按相似度排序
- 双向 ComfyUI 集成与 AI-toolkit LoRA 训练，含 GPU 调度
- 全部模型本地运行（CPU/CUDA/Apple Silicon/ROCm），无云 API

## 适用场景

- 为几十万张照片建立可按内容和人脸搜索的本地图库
- 用自动打标加人工复核队列批量整理图片
- 从某个人物或集合直接训练 LoRA 并管理模型货架
- 通过 ComfyUI 工作流生成、局部重绘并回存带标签的结果

## 场景标签

`图像生成` `语义搜索` `人脸识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the
> L204: - A REST API, and `pixlstash-mcp` for AI agents (below).

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 102 --> 170
    line [107, 133, 137, 139, 141, 145, 149, 150, 152, 153, 155, 156, 158, 160, 162, 163, 165, 165]
```

2026-11-17 107 → 2026-12-16 165（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `3a8c6c18986a` · [字段定义](../../DATASET.md)*
