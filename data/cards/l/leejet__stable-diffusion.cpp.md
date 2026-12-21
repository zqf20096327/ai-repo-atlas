# leejet/stable-diffusion.cpp

⭐ 8,400 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 的扩散模型推理引擎，本地生成图像与视频**

基于 ggml 的纯 C/C++ 实现扩散模型推理，无外部依赖；支持 SD、FLUX、Qwen Image、Wan 视频、LTX 等数十种图像/图像编辑/视频/视频超分模型，以及 LoRA、ControlNet、IP-Adapter、PhotoMaker 等组件。权重支持 ckpt/safetensors/GGUF 并可互相转换。后端覆盖 CPU（AVX 系列）、CUDA、Vulkan、Metal、OpenCL、SYCL，平台覆盖 Linux/macOS/Windows/Android。提供内置 Web UI 的 sd-server 与命令行 sd-cli 两种使用方式。README 声明项目处于活跃开发期，API 与命令行选项可能频繁变更。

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

- 纯 C/C++ 实现且无外部依赖，支持 CPU 与多种 GPU 后端
- 内置 Web UI 与 CLI 两种生成入口
- 覆盖图像、图像编辑、视频生成与视频超分类模型
- 支持 GGUF/safetensors/ckpt 权重及量化转换

## 适用场景

- 在没有 Python 环境的机器上本地生成图像
- 在 CPU 或无 CUDA 的 GPU（Vulkan/Metal/OpenCL）上跑扩散模型
- 以服务形式部署本地图像/视频生成接口
- 将模型权重转换为 GGUF 以降低显存/内存占用

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Diffusion model(SD,Flux,Wan,...) inference in pure C/C++
> L35: - Plain C/C++ implementation based on ggml, working in the same way as llama.cpp
> L37: - Built-in Web UI for image and video generation

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 8078 --> 8429
    line [8107, 8111, 8120, 8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222, 8241, 8274, 8294, 8312, 8316, 8328, 8339, 8349, 8365, 8374, 8386, 8400]
```

2026-11-22 8,107 → 2026-12-21 8,400（+293）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d628ecb231fe` · [字段定义](../../DATASET.md)*
