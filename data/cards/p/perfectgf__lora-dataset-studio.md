# perfectgf/lora-dataset-studio

⭐ 476 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 个人维护

**本地图像/视频 AI 工作室：建数据集并训练 LoRA**

基于 ComfyUI 的本地自托管工作室，在浏览器中使用、无节点图界面。功能覆盖从单张人像生成数据集变体、抠图、图像放大与修复、图生视频（最长 15 秒）、视频背景替换，以及通过 AI Toolkit 或 Fizgig 训练角色/风格 LoRA 并对比 checkpoint。支持 Krea 2、FLUX、Qwen-Image 2.1、Z-Image、SDXL、MiniMax H3 等模型。16 个公开插件按需安装；标注 member 的功能需要付费会员，其余免费供非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从一张人像生成多角度/表情/服装变体构建数据集
- 内置 AI Toolkit 与 Fizgig 两种训练器及预设，无需写配置文件
- 同一 prompt/seed 下并排对比多个 LoRA checkpoint
- 图片生成、编辑、放大、抠图、图生视频集中在一个浏览器界面

## 适用场景

- 为自己的照片训练一个角色 LoRA 并批量出图
- 整理大文件夹、筛选去重并批量生成图片描述
- 把静态照片转成短视频或替换视频背景
- 把数据集发布到 Hugging Face、模型发布到 Civitai

## 场景标签

`图像生成` `视频生成` `微调` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Create and edit images, train your own LoRAs and make videos from your photos in one local AI studio.**
> L5: Build a training dataset from one portrait, remove the background from a photo or turn a still image into a video. W
> L72: - **AI Toolkit** trains characters, styles, concepts and sliders from your browser for Krea 2, FLUX.1, FLUX.2 Klein

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 354 --> 487
    line [365, 382, 384, 401, 406, 408, 409, 410, 413, 415, 418, 423, 431, 441, 445, 447, 457, 463, 467, 468, 474, 476, 476]
```

2026-11-25 365 → 2026-12-24 476（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `708132f608d7` · [字段定义](../../DATASET.md)*
