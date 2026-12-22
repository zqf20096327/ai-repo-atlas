# leejet/stable-diffusion.cpp

⭐ 8,415 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 的扩散模型推理引擎，本地生成图像与视频**

基于 ggml 的纯 C/C++ 实现扩散模型推理，与 llama.cpp 工作方式相同；支持 SD/FLUX/Qwen Image/Wan 等大量图像、图像编辑与视频模型，内置 Web UI 与 sd-cli 命令行，可读取 ckpt/safetensors/GGUF 权重并转换格式。提供 CPU、CUDA、Vulkan、Metal、OpenCL、SYCL 多后端，无外部依赖，可在 Linux/macOS/Windows/Android 运行。项目处于活跃开发期，API 与命令行选项可能频繁变动。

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

- 支持数十种图像、图像编辑与视频模型（SD/FLUX/Qwen Image/Wan/LTX 等）
- CPU/CUDA/Vulkan/Metal/OpenCL/SYCL 多后端，无外部依赖
- 内置 Web UI 与 CLI 两种生成方式，支持 LoRA、ControlNet、IP-Adapter
- 支持 GGUF/safetensors/ckpt 权重格式及格式转换

## 适用场景

- 本地无外部依赖地运行扩散模型生成图片
- 在 CPU 或 Vulkan/ Metal 设备上做图像与视频推理
- 将模型权重转换为 GGUF 进行量化推理

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Diffusion model(SD,Flux,Wan,...) inference in pure C/C++
> L35: - Plain C/C++ implementation based on ggml, working in the same way as llama.cpp
> L37: - Built-in Web UI for image and video generation

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 8081 --> 8445
    line [8111, 8120, 8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222, 8241, 8274, 8294, 8312, 8316, 8328, 8339, 8349, 8365, 8374, 8386, 8400, 8415]
```

2026-11-23 8,111 → 2026-12-22 8,415（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d4caaf65d9cd` · [字段定义](../../DATASET.md)*
