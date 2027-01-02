# Pikselkroken/pixlstash

⭐ 170 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 个人维护

**摄影师桌面图库：本地 AI 检索打标，连接 ComfyUI 与 LoRA 训练**

面向摄影师与创作者的桌面图片库应用，提供语义搜索（CLIP）、人脸检测识别（InsightFace）、自动打标与描述、异常检测、目标分割，以及 ComfyUI 双向集成、inpaint 编辑与基于 AI-toolkit 的 LoRA 训练。所有模型在本机运行，不调用云 API；支持 NVIDIA CUDA、Apple Silicon GPU，AMD ROCm 标注为实验性。另有带浏览器界面的 headless 服务器形态；无移动端后台同步。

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

- CLIP 语义搜索覆盖全库，含图片内文字（OCR）匹配
- 人脸识别分组、按相似度排序与反向图片搜索
- ComfyUI 双向集成：运行工作流、工作流卡片与配方复用
- 基于 AI-toolkit 从人物/集合训练 LoRA，附损失曲线页面

## 适用场景

- 整理上万张照片，按内容、人脸或图中文字检索
- 给图片批量生成标签与描述并人工复核
- 从 ComfyUI 生成与编辑图片，结果自动归档打标
- 为自己的人物或图集训练 LoRA 模型

## 场景标签

`图像生成` `语义搜索` `人脸识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the
> L204: - A REST API, and `pixlstash-mcp` for AI agents (below).

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 154 --> 170
    line [155, 156, 158, 160, 162, 163, 165, 166, 168, 167, 168, 169, 169]
```

2026-12-03 155 → 2027-01-02 169（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `54a7461e491c` · [字段定义](../../DATASET.md)*
