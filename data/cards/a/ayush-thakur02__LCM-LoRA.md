# ayush-thakur02/LCM-LoRA

⭐ 33 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ayush-thakur02/LCM-LoRA) · [官网](https://ayush-thakur02.github.io) · 个人维护

**少步文生图 Colab 笔记本：LCM LoRA 加速 Stable Diffusion**

以 Google Colab 笔记本形式提供的少步图像生成工作流：基于 Latent Consistency Models 与 LoRA 适配器，支持 SDXL、SD 1.5、SSD-1B 三个基础模型与其匹配的 LCM LoRA 适配器。流程为安装 diffusers/accelerate、选择模型对、以 fp16 加载 LCMScheduler 管线、少量推理步数生成图像，默认 SDXL 四步、guidance 1.0。定位为参考笔记本而非训练或评测框架，不承诺速度或质量基准，模型下载与输出受上游模型条款约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SDXL / SD 1.5 / SSD-1B 三个基础模型及匹配 LCM LoRA 适配器
- 默认 SDXL 路径 4 步推理、guidance scale 1.0，参数可调
- fp16 加载 LCMScheduler 管线
- MIT 许可的参考笔记本，单文件即可运行

## 适用场景

- 在 Colab GPU 上少步生成图像而无需本地环境
- 快速尝试不同基础模型与 LCM LoRA 的组合
- 学习 diffusers 管线加载与 LCM 调度器用法

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: Few-step image generation with Latent Consistency Models and LoRA adapters, packaged as a
> L19: 4. Generate an image from a prompt with a small number of inference steps.

## 星数曲线

```mermaid
xychart-beta
    title "ayush-thakur02/LCM-LoRA 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-11"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-28 33 → 2026-12-11 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `26b2c66ae671` · [字段定义](../../DATASET.md)*
