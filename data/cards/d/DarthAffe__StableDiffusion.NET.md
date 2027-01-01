# DarthAffe/StableDiffusion.NET

⭐ 120 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DarthAffe/StableDiffusion.NET) · 个人维护

**为 .NET 开发者封装 stable-diffusion.cpp 的图像/视频生成库**

基于 stable-diffusion.cpp 的 C# 封装，通过 NuGet 分发；启动时按系统自动选择并下载匹配的原生后端（CPU/Vulkan/CUDA/ROCm/Sycl），也可指定本地库。API 支持文生图、图生图、批量与种子控制、视频生成、DGL 脚本执行，并把生成参数以 Stable Diffusion WebUI 兼容格式写入 PNG 元数据、可再读回。绑定与参数代码由 Generator 从上游头文件自动生成，需 .NET 10 或更新版本。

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

- 自动选择并从官方 release 下载原生后端，支持 CPU/Vulkan/CUDA/ROCm/Sycl
- 支持文本/图像生成、批量与种子控制、视频生成与 DGL 脚本
- PNG 元数据写入与 Stable Diffusion WebUI 兼容格式读回
- 绑定代码从上游头文件自动生成，与 stable-diffusion.cpp 版本同步

## 适用场景

- 在 .NET 应用中集成文生图/图生图功能
- 离线环境部署本地扩散模型推理（预下载后端目录）
- 用 C# 调用 FLUX、SDXL、Qwen-Image、Wan 等模型生成图像或视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Based on https://github.com/leejet/stable-diffusion.cpp
> L11: Install the StableDiffusion.NET-Nuget (requires .NET 10 or newer) and load the native library before using anything
> L81: foreach (GeneratedImage image in sd.GenerateImages(ImageGenerationParameter.TextToImage("A beautiful tree").WithSiz

## 星数曲线

```mermaid
xychart-beta
    title "DarthAffe/StableDiffusion.NET 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-30", "2027-01-01"]
    y-axis "stars" 118 --> 121
    line [120, 119, 120, 120]
```

2026-12-03 120 → 2027-01-01 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3a597b3fa1c1` · [字段定义](../../DATASET.md)*
