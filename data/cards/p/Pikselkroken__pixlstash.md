# Pikselkroken/pixlstash

⭐ 168 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 个人维护

**面向摄影师与创作者的本地 AI 图库：搜索、打标、生成与 LoRA 训练**

面向摄影师和创作者的桌面图库应用：用 CLIP 做全库语义搜索（含图片内文字），InsightFace 做人脸检测识别并聚合成人物，WD14/Florence-2/JoyCaption 等引擎打标，DINOv3 做异常检测，并支持检测分割、重复审阅、撤销/快照、只读分享链接与 REST API。通过双向集成 ComfyUI 运行工作流与局部重绘，经 AI-toolkit 从人物或集合训练 LoRA。所有模型在本地硬件运行，无云 API；另有完整浏览器界面的 headless 服务器形态。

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

- CLIP 语义搜索覆盖整库，含图片内文字（票据/截图）
- 人脸识别聚合成人物，支持按脸搜索与反向相似图搜索
- 双向 ComfyUI 集成：运行工作流、局部重绘、配方保存重跑
- 基于 AI-toolkit 从人物或集合训练 LoRA，含损失曲线页

## 适用场景

- 整理数万张照片，按内容或人脸快速检索
- 本地打标与描述生成，经审阅队列核实自动标签
- 从 ComfyUI 生成/编辑图片并把结果自动归档入库
- 基于自己的人物照片集训练 LoRA 模型

## 场景标签

`图像生成` `语义搜索` `人脸识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L40: - Semantic search with CLIP (OpenCLIP ViT-B-32) across the whole library,
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 151 --> 169
    line [152, 153, 155, 156, 158, 160, 162, 163, 165, 166, 168, 167, 168, 168]
```

2026-11-26 152 → 2026-12-25 168（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `83aaa90796ff` · [字段定义](../../DATASET.md)*
