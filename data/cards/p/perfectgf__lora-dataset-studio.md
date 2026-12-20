# perfectgf/lora-dataset-studio

⭐ 467 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 组织维护

**本地自托管的图像/视频生成与 LoRA 数据集训练工作台**

LDS 在浏览器标签页中集成图像生成、编辑、放大、去水印、图生视频与 LoRA 数据集构建训练功能，底层由 ComfyUI 驱动但不暴露节点图。支持本地 GPU 引擎（Krea 2、FLUX.2 Klein、Qwen-Image 2.1、Z-Image、SDXL）与 API 引擎（Gemini、ChatGPT、OpenRouter）混合出图；数据集侧提供参考照补拍生成、Image Bank 批量评分分组、模型匹配式打标，训练经 ai-toolkit 一键配置并对比 checkpoint。核心无 GPU 可运行；会员版解锁部分功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 81 个工具覆盖数据集构建、打标、训练到 checkpoint 对比
- 本地 GPU 引擎与 API 引擎可拆分同一批次并标记来源
- Image Bank 一次评分得到美学/NSFW/风格排名、去重分组与人脸聚类
- Windows ZIP 解压即用，另提供 Docker、Pinokio 与租用 GPU 路径

## 适用场景

- 为角色/概念/风格训练 LoRA 建立并清洗数据集
- 用 Image Bank 整理几千张图片的文件夹并筛出训练素材
- 在本地 GPU 上用 ai-toolkit 训练并排对比 LoRA checkpoint
- 生成或编辑图片、制作短视频片段并放大修复

## 场景标签

`图像生成` `视频生成` `微调` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: LDS puts the latest open image and video models behind one browser tab. ComfyUI runs underneath, without a node grap
> L10: - **Train your own models**: LDS builds the dataset from one photo or a big folder, writes the captions, trains the
> L20: - **Build LoRA datasets**: import your photos, ZIPs or folders, or generate the missing shots from one reference ph

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 349 --> 477
    line [359, 362, 365, 382, 384, 401, 406, 408, 409, 410, 413, 415, 418, 423, 431, 441, 445, 447, 457, 463, 467]
```

2026-11-21 359 → 2026-12-20 467（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9aafa73b9288` · [字段定义](../../DATASET.md)*
