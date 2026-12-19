# Yzmblog/DMAD

⭐ 277 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Yzmblog/DMAD) · [官网](https://yzmblog.github.io/projects/DMAD/) · 组织维护

**扩散模型对抗蒸馏方法 DMAD：少步生成音视频的模型与代码**

DMAD 是 ICLR 2027 论文的官方仓库，提出把分布匹配蒸馏转化为分类式对抗蒸馏，省去 DMD 所需的辅助扩散模型。仓库提供基于 MiniMax-H3（33B 文本到音视频模型）训练的 4 步与 8 步学生 LoRA（rank 128，约 1.4 GB）、推理脚本 inference.py、Diffusers 管线脚本、ComfyUI 工作流，以及 ImageNet-64/SDXL/Wan2.1/MiniMax-H3 的训练代码。推理默认输出 1344x768、124 帧带立体声音频的视频；`--low-vram` 支持逐层流式加载权重，可在 8 GB 消费级 GPU 上运行。下载基座模型约需 170 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 步/8 步 MiniMax-H3 学生 LoRA，生成 1344x768 带原生立体声音频的视频
- `--low-vram` 逐层流式加载，8 GB 消费级 GPU 可运行（int8 权重可选）
- 提供 Diffusers 管线与 ComfyUI 工作流两种使用方式
- 训练代码覆盖 ImageNet-64、SDXL、Wan2.1、MiniMax-H3，并放出训练数据

## 适用场景

- 在消费级 GPU 上用少量步数生成带音频的视频
- 复现论文中的少步蒸馏实验与评测
- 把 DMAD 学生 LoRA 集成到 ComfyUI 工作流中
- 基于 Wan2.1 训练数据自行训练蒸馏学生模型

## 场景标签

`视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L57: > Distribution Matching Distillation (DMD) trains a few-step student on the difference between target and student
> L73: * 🪐 Three DMAD student LoRAs (rank 128, 1.4 GB each): `lora_critic` (the checkpoint of the paper), `full_critic` (a
> L75:  (the sampler of all results in the paper), on one 80 GB GPU or, with `--low-vram`, on an 8 GB consumer GPU

## 星数曲线

```mermaid
xychart-beta
    title "Yzmblog/DMAD 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 264 --> 278
    line [265, 266, 268, 267, 269, 270, 272, 273, 274, 275, 277, 276, 277, 277]
```

2026-11-20 265 → 2026-12-19 277（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fbefc6fb060b` · [字段定义](../../DATASET.md)*
