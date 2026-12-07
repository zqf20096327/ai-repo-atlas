# leejet/stable-diffusion.cpp

⭐ 8,222 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 实现的扩散模型推理引擎，本地生成图像/视频**

基于 ggml 的纯 C/C++ 扩散模型推理实现，无需外部依赖，以 llama.cpp 相同的方式工作。支持 SD1.x-SD3.5、FLUX 系列、Qwen Image、Wan 视频、LTX 等大量图像编辑与视频模型的 Day-0 接入；后端覆盖 CPU（AVX/AVX2/AVX512）、CUDA、Vulkan、Metal、OpenCL、SYCL，可运行于 Linux/macOS/Windows/Android。权重支持 ckpt/safetensors/GGUF 并可互相转换，内置 Web UI 与 sd-cli 命令行两种使用方式，支持 LoRA、ControlNet、IP-Adapter、TAESD、Flash Attention 等特性。项目处于活跃开发期，API 与命令行选项可能频繁变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 C/C++ 实现基于 ggml，无外部依赖，支持 Linux/macOS/Windows/Android
- 后端覆盖 CPU/CUDA/Vulkan/Metal/OpenCL/SYCL，权重支持 ckpt/safetensors/GGUF
- 内置 Web UI 与 CLI 两种图像/视频生成方式
- 支持 LoRA、ControlNet、IP-Adapter、PhotoMaker、ESRGAN 放大与权重转换

## 适用场景

- 在没有 Python 环境的设备上本地运行扩散模型生成图像
- 在 CPU 或 Vulkan/Metal 设备上推理 SD/FLUX/Wan 等模型
- 转换和量化模型权重为 GGUF 格式以便本地部署
- 通过内置 Web UI 或 CLI 完成文生图与图像编辑

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Diffusion model(SD,Flux,Wan,...) inference in pure C/C++
> L34: - Plain C/C++ implementation based on ggml, working in the same way as llama.cpp
> L36: - Built-in Web UI for image and video generation

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7727 --> 8267
    line [7772, 7938, 7972, 7985, 7996, 8006, 8012, 8031, 8045, 8058, 8067, 8081, 8092, 8107, 8111, 8120, 8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222]
```

2026-11-07 7,772 → 2026-12-07 8,222（+450）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `df06bdacf629` · [字段定义](../../DATASET.md)*
