# perfectgf/lora-dataset-studio

⭐ 476 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 个人维护

**面向 LoRA 训练者的本地数据集构建与训练工作台**

运行于浏览器的自托管 AI 图像/视频工作室：从单张参考照片生成数据集、整理与打标图像、以预设配方训练 LoRA 并对比 checkpoint。本地生成通过向 ComfyUI 发送现成工作流实现，本地训练底层使用 ai-toolkit；核心功能无需 GPU，自动打标与本地训练有显存门槛（约 8–48 GB），无 NVIDIA GPU 时可租用 vast.ai/RunPod 云端 GPU。Windows 提供压缩包安装，另支持 Docker、Pinokio、Linux/macOS 启动脚本。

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

- 从单张参考照片生成数据集，支持多种主体类型与 shot catalog
- Image Bank 对大文件夹评分、去重、聚类并筛选进入数据集
- 无需写配置的训练配方，底层为 ai-toolkit，支持本地与云端训练
- 浏览器单页操作，本地生成走 ComfyUI 现成工作流，无节点图

## 适用场景

- 给角色/概念/风格训练 LoRA 前构建和清洗数据集
- 批量整理几千张图片并挑选均衡子集
- 在同一数据集上并行跑多个云端训练对比配置

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **A local AI studio with built-in LoRA training, 16 public plugins and add-ons like Creative Library.**
> L68: LDS runs in your browser. You can use a generated image as the first frame of a video or add it to a training datas
> L126: Pick a recipe for Krea 2, FLUX.1, FLUX.2 Klein, Qwen-Image 2.1, Z-Image, SDXL or Anima. LDS fills in the ai-toolki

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `de61bb05eed8` · [字段定义](../../DATASET.md)*
