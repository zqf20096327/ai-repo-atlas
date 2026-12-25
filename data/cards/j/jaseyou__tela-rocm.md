# jaseyou/tela-rocm

⭐ 20 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/jaseyou/tela-rocm) · 个人维护 · 中文 README

**AMD RDNA 3/4 GPU 上的图像视频生成推理引擎社区移植版**

上游 sfumato-ai/tela（v0.5.21）的非官方社区 ROCm/HIP 移植，将面向 MiniMax-H3、Qwen-Image 2.1、Krea 2、Ideogram 4.6-dev 等模型的 C++20/HIP 推理引擎带到 AMD RDNA 3/4/3.5 GPU。核心机制包括硬件 v_wmma W4A8 量化内核、Spark 稀疏注意力、RelayVSR/SeedVR2 上采样、SelfLift 3D 潜空间放大，以及 OpenAI 兼容的 tela serve 服务。仅支持 Linux x86_64，需从源码用 CMake 编译，依赖 ROCm 7.2.4 或 10.2 工具链；许可证为 BUSL-1.1（年收入/融资 100 万美元以下免费商用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 RDNA 3/4 的原生硬件 v_wmma W4A8 内核与 Spark 稀疏注意力
- 支持 Qwen-Image 2.1、Krea 2、Ideogram 4.6-dev 等 4 个图像引擎家族
- RelayVSR ×2/×4、SeedVR2 7B 上采样与 SelfLift 3D 潜空间放大
- OpenAI 兼容的 tela serve 服务接口

## 适用场景

- 在 7900 XTX 或 R9700 上本地生成 Qwen-Image / Krea 2 图像
- 在 AMD GPU 上做视频超分和 1080p/2K 长视频渲染
- 用 OpenAI 兼容接口把本地图像生成模型接入现有工具链

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L6:  Bare-metal C++20 / HIP inference engine for MiniMax-H3 video/audio/stills, Qwen-Image 2.1, Krea 2, Ideogram 4.6-dev
> L44:  - **Upstream `v0.5.20` Features Verified on ROCm:** `SelfLift` 3D latent upscaler (`--latent-upscaler`), `RelayVSR

## 星数曲线

```mermaid
xychart-beta
    title "jaseyou/tela-rocm 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 21
    line [5, 7, 11, 14, 16, 17, 18, 20]
```

2026-12-18 5 → 2026-12-25 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5c99e91bbba1` · [字段定义](../../DATASET.md)*
