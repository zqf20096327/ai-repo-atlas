# julienkay/tools.doji.diffusers

⭐ 67 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/julienkay/tools.doji.diffusers) · 个人维护

**Unity 开发者在端侧运行 Stable Diffusion 等扩散模型生成图像**

Hugging Face diffusers 的 Unity 移植包，基于 Unity Inference Engine 在设备端运行预训练扩散模型：支持 Stable Diffusion、SDXL、FLUX 文生图，以及 Marigold 深度估计，配合 ControlNet 保持输入图像结构。模型从 Hugging Face Hub 加载，支持 pipeline 仓库、单文件 checkpoint 与 GGUF 量化格式。提供 CPU offload 降低显存占用，并给出 RTX 3060 上的耗时与显存参考表。通过 OpenUPM 安装，附 EditMode 测试与模型导出脚本。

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

- 支持 Stable Diffusion、SDXL、FLUX 文生图与 Marigold 深度估计
- 从 Hugging Face Hub 加载 pipeline、单文件 checkpoint 与 GGUF 文件
- CPU offload 使显存占用减半（5.5 GB 可跑 512px）
- SDXL + ControlNet 边缘条件重绘

## 适用场景

- 在 Unity 应用/游戏中实现离线文生图
- 对场景图像做深度估计
- 用 ControlNet 按边缘图重绘风格化图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A Unity port of Hugging Face diffusers. Generate images with Stable Diffusion, SDXL and FLUX, and estimate depth wit
> L28: using var pipe = await Flux3KleinPipeline.FromSingleFileAsync("AtomicChat/FLUX-3-Image-Klein-GGUF",
> L32: Models come from the Hugging Face Hub. In the Editor, AI Model Hub downloads them on first use. Loading models cove

## 星数曲线

```mermaid
xychart-beta
    title "julienkay/tools.doji.diffusers 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-12"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-11-26 66 → 2026-12-12 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `65742ad10802` · [字段定义](../../DATASET.md)*
