# julienkay/tools.doji.diffusers

⭐ 67 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/julienkay/tools.doji.diffusers) · 组织维护

**Unity 开发者在端侧运行扩散模型生成图像的包**

Hugging Face diffusers 的 Unity 移植，基于 Unity Inference Engine 在设备端运行预训练扩散模型：支持 Stable Diffusion、SDXL（含 ControlNet）、FLUX 文生图，RD Flow 64 像素画生成，以及 Marigold 深度估计。模型从 Hugging Face Hub 加载，覆盖 pipeline 仓库、单文件 checkpoint 与 GGUF 文件；附 CPU offload 控制 GPU 显存占用，并给出 RTX 3060 上的耗时与显存实测表。通过 OpenUPM 安装，作者为 Doji Technologies。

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

- 端侧运行 Stable Diffusion、SDXL、FLUX 等文生图管线
- 支持 Marigold 深度估计（含不确定性）与 RD Flow 64 像素画
- 加载 pipeline 仓库、单文件 checkpoint 与 GGUF 文件
- CPU offload 将活跃模型独占 GPU，显存占用减半

## 适用场景

- 在 Unity 应用/游戏内离线生成图像，无需云端服务
- 用 ControlNet 保持边缘结构做图像风格化
- 从单张图像估计深度图及不确定性
- 按调色板与透明度生成 64×64 像素画素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A Unity port of Hugging Face diffusers. Generate images with Stable Diffusion, SDXL and FLUX, draw pixel art with RD
> L28: using var pipe = await Flux3KleinPipeline.FromSingleFileAsync("AtomicChat/FLUX-3-Image-Klein-GGUF",
> L50: For example, square FLUX.3 [klein] images on an RTX 3060 12 GB, with Q8_0 weights, 16 steps and flash attention. CP

## 星数曲线

```mermaid
xychart-beta
    title "julienkay/tools.doji.diffusers 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-22"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-11-26 66 → 2026-12-22 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `54d6c56d91d6` · [字段定义](../../DATASET.md)*
