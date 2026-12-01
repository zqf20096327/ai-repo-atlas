# leejet/stable-diffusion.cpp

⭐ 8,160 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 的扩散模型推理引擎：本地生成图像与视频**

基于 ggml 的纯 C/C++ 实现的扩散模型推理工具，无外部依赖，支持 SD/FLUX/Qwen Image/Wan 等大量图像、图像编辑、视频与视频放大模型，提供 CLI（sd-cli）与内置 Web UI 服务器（sd-server）两种使用方式。权重支持 ckpt/safetensors/GGUF 格式并可互相转换；后端覆盖 CPU（AVX 系列指令集）、CUDA、Vulkan、Metal、OpenCL、SYCL，支持 LoRA、ControlNet、IP-Adapter、Flash Attention 等特性。预编译二进制可从 releases 下载，也可从源码构建；项目处于活跃开发期，API 与命令行选项可能频繁变动。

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

- 支持图像生成、图像编辑、视频生成与视频放大多类模型
- CPU/CUDA/Vulkan/Metal/OpenCL/SYCL 多后端，跨 Linux/macOS/Windows/Android 运行
- 支持 .ckpt/.safetensors/.gguf 权重格式及格式转换
- 内置 Web UI 与 CLI 两种生成入口

## 适用场景

- 在本地 CPU 或多种 GPU 上运行扩散模型生成图片
- 不依赖 Python 环境部署图像/视频生成能力
- 将模型权重转换为 GGUF 后进行量化推理
- 通过 Web UI 或命令行批量生成图像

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
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 7734 --> 8198
    line [7814, 7826, 7833, 7844, 7854, 7772, 7938, 7972, 7985, 7996, 8006, 8012, 8031, 8045, 8058, 8067, 8081, 8092, 8107, 8111, 8120, 8138, 8144, 8151, 8156, 8160, 8160]
```

2026-10-29 7,814 → 2026-12-01 8,160（+346）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `91251e0aeb74` · [字段定义](../../DATASET.md)*
