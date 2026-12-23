# perfectgf/lora-dataset-studio

⭐ 476 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 个人维护

**给创作者本地自托管的数据集构建与 LoRA 训练工作台**

基于 ComfyUI 的自托管浏览器工作台：从照片、文件夹或视频出发，提供图像整理评分（Image Bank）、自动打标、水印去除、数据集缺失视角生成、多引擎批量生成，以及无配置化的 LoRA 训练（经 ai-toolkit）与 checkpoint 对比测试。核心功能无 GPU 可运行，自动打标约需 8 GB、本地生成约 16 GB、训练视模型 10–48 GB；无本地显卡可通过 LDS Cloud 租用 vast.ai GPU。含 17 个公开插件，会员插件经 Patreon 提供，公开功能免会员可用。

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

- 从单张参考照生成缺失视角并构建 Character/Concept/Style 数据集
- Image Bank 单次评分输出美学/NSFW/风格排序、重复分组与嵌入
- 无配置训练：按模型预设填充 ai-toolkit 设置并按数据集规模缩放步数
- 本地生成经 ComfyUI 预置工作流，无需搭建节点图

## 适用场景

- 从一组人像照片训练角色 LoRA 并逐帧对比 checkpoint 效果
- 整理数千张图片的文件夹，筛选平衡的候选集进入数据集
- 替换视频中的角色并核对动作与时序还原度
- 无本地显卡时在租用的云 GPU 上完成训练与生成

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Build training datasets from your photos and videos, train LoRAs locally or in the cloud, and compare the results 
> L72: Start with a portrait, a folder of images or a video. In your browser, select training examples, write captions, tr
> L130: Pick a recipe for Krea 2, FLUX.1, FLUX.2 Klein, Qwen-Image 2.1, Z-Image, SDXL or Anima. LDS fills in the ai-toolki

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 351 --> 487
    line [362, 365, 382, 384, 401, 406, 408, 409, 410, 413, 415, 418, 423, 431, 441, 445, 447, 457, 463, 467, 468, 474, 476]
```

2026-11-24 362 → 2026-12-23 476（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `36fd1474bf46` · [字段定义](../../DATASET.md)*
