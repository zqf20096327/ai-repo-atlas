# LoganBooker/SesquiLSR

⭐ 123 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/LoganBooker/SesquiLSR) · 个人维护

**为扩散模型用户提供 1.0-2.0x 任意倍率的潜空间上采样器**

一个轻量潜空间上采样模型（约 3M 参数、约 12MB 权重、潜空间推理约 6ms），支持 SDXL、Flux、Flux2、Wan 2.1、Qwen Image、Anima 等模型的 VAE 潜变量在 1.0x-2.0x 区间内任意分数倍缩放，通过 PixelShuffle 到 2x 再学习式降采样到目标尺寸。以 safetensors 预训练权重发布，附带 ComfyUI 节点（git clone 到 custom_nodes 即用）和 Python 加载接口。作者定位其用途是替代双线性/双三次的原始潜空间插值，输出仍需第二遍去噪精修。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一架构支持 SDXL/Flux/Flux2/Wan 2.1/Qwen Image/Anima 等多模型
- 1.0x-2.0x 区间任意分数倍率缩放，默认步进 0.05
- 约 3M 参数、约 12MB 权重，潜空间推理约 6ms，无需 VAE 往返
- 通过 VAE 格式适配器复用权重，新模型无需重训练

## 适用场景

- ComfyUI 工作流中对潜变量做任意倍率上采样后再二遍去噪
- 为不同 VAE 的扩散模型管线复用同一上采样权重
- 替代双线性/双三次潜空间插值以降低第二遍所需去噪强度

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Latent upscaler supporting arbitrary scales between 1.0-2.0x for various models/VAEs. The name comes from *sesqui*- 
> L7: - **Multi-model support** - SDXL, Flux, Z-Image Turbo, Flux2 Klein, Krea 2, Wan 2.1, Qwen Image and Anima from a sin
> L11: - **ComfyUI node included** - drop-in, no model or VAE connection required

## 星数曲线

```mermaid
xychart-beta
    title "LoganBooker/SesquiLSR 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-07"]
    y-axis "stars" 114 --> 124
    line [115, 116, 117, 118, 119, 120, 121, 123, 123]
```

2026-11-07 115 → 2026-12-07 123（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `526b90ba1854` · [字段定义](../../DATASET.md)*
