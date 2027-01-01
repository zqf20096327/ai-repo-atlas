# BennyDaBall930/ComfyUI-Latent-Tiled-PiD

⭐ 17 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/BennyDaBall930/ComfyUI-Latent-Tiled-PiD) · 个人维护

**ComfyUI 节点：潜空间分块 PiD 解码，输出无接缝超大图**

以两个原生 ComfyUI 节点实现的潜空间原生分块解码：在 KSampler 与 SaveImage 之间将生成潜空间切为重叠分块，逐块按 1024→4096 训练包络送入 NVIDIA PiD 解码，再用升余弦羽化权重融合像素，避开单次超包络解码的色彩崩塌。Size Picker 提供 9 种宽高比 56 个实测预设（最高 244MP），输出固定为潜空间 4 倍分辨率；另附 QA 节点对比 VAE 解码输出 chroma delta 与阴影绿偏。已在 Krea 2 Turbo、FLUX.2 Klein 4B/9B 与 Z-Image-Turbo 上跑通实测流程，PiD 权重为 NVIDIA 非商业许可。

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

- 潜空间分块解码 + 羽化融合，实测最高 244MP 无接缝输出
- 56 个实测预设覆盖 9 种宽高比，输出恒为潜空间 4 倍
- QA 节点量化 chroma delta 与阴影绿偏，判定解码是否崩塌
- 支持 qwen/flux2/flux1/sd3/sdxl 潜空间格式（后两者未实测）

## 适用场景

- 将 2MP 潜空间放大输出为数十 MP 的无接缝成图
- 为 ComfyUI 工作流添加 PiD 大幅面解码节点
- 用 QA 节点检测新分辨率或新模型组合下的色彩崩塌

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: (Pixel Diffusion Decoder, arXiv:2605.23902) as native ComfyUI
> L100: `MODEL + CONDITIONING + LATENT -> IMAGE`

## 星数曲线

```mermaid
xychart-beta
    title "BennyDaBall930/ComfyUI-Latent-Tiled-PiD 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2df7c04b0019` · [字段定义](../../DATASET.md)*
