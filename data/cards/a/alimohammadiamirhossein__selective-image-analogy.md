# alimohammadiamirhossein/selective-image-analogy

⭐ 5 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/alimohammadiamirhossein/selective-image-analogy) · [官网](https://selective-image-analogy.github.io/) · 组织维护

**研究代码：从前后示例对中选择性迁移指定编辑到新图像**

SIGGRAPH Asia 2026 论文的官方实现，基于 FLUX.2-Klein 与 Qwen-Image-2.1 两个骨干。核心机制：对提示词中的编辑短语施加 token 级掩码削弱不需要的编辑，并用门控适配器（ExLoRA）在生成时抑制它们；两阶段训练（AnaLoRA 学完整类比，ExLoRA 做 token 门控抑制），另有可选的概念抑制向量（CSV）。提供推理、两阶段训练、基准评估脚本，发布权重与 Multi-Edit Analogy 数据集于 Hugging Face。推理约需 34 GB GPU 显存，训练在 97 GB GPU 上进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 级掩码 + ExLoRA 门控实现编辑的按需选择迁移
- 两个骨干（FLUX.2-Klein / Qwen-Image-2.1），支持 2–4 个同时编辑
- 发布 Multi-Edit Analogy 数据集与分阶段预训练权重
- 评估含 VLM 判分（Qwen3-VL-32B）与 CLIP/LPIPS/DINOv2 指标

## 适用场景

- 给定一组前后对比示例，只把其中部分编辑应用到新图
- 复现论文的选择性图像类比基准评测
- 基于 released weights 做扩散模型图像编辑研究

## 场景标签

`图像生成` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Image analogy copies the change shown by a before/after pair (**A**, **A'**) onto a new image **B**. A single pair 
> L15: This repository contains the code for two backbones, FLUX.2-Klein (`flux2_klein`) and Qwen-Image-2.1 (`qwen_image21
> L76: ## Inference

## 星数曲线

```mermaid
xychart-beta
    title "alimohammadiamirhossein/selective-image-analogy 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-29 3 → 2026-12-07 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cbb59905349a` · [字段定义](../../DATASET.md)*
