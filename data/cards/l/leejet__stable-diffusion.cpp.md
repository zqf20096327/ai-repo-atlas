# leejet/stable-diffusion.cpp

⭐ 8,443 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 实现的扩散模型推理引擎，本地生成图像与视频**

基于 ggml 的纯 C/C++ 扩散模型推理实现，支持 SD、FLUX、Qwen Image、Wan 等数十种图像/图像编辑/视频/视频超分模型，覆盖 LoRA、ControlNet、IP-Adapter、PhotoMaker 等组件。提供内置 Web UI 的服务器模式与 CLI 两种使用方式，支持 CPU（AVX 系列指令集）、CUDA、Vulkan、Metal、OpenCL、SYCL 后端，读取 ckpt/safetensors/GGUF 权重并可转换格式。无外部依赖，提供预编译二进制，也可从源码构建；项目处于活跃开发期，API 与命令行选项可能频繁变更。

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

- 数十种图像、图像编辑与视频模型支持，含多款 Day-0 支持
- CPU/CUDA/Vulkan/Metal/OpenCL/SYCL 六种后端，跨 Linux/macOS/Windows/Android 运行
- 内置 Web UI 与 CLI 两种生成入口
- 读取 ckpt/safetensors/GGUF 权重并提供格式转换

## 适用场景

- 本地离线用文生图模型生成图片
- 在无 Python 环境的设备上运行扩散模型推理
- 用单条 CLI 命令对已有模型做 img2img 与超分

## 场景标签

`图像生成` `推理引擎` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Diffusion model(SD,Flux,Wan,...) inference in pure C/C++
> L35: - Plain C/C++ implementation based on ggml, working in the same way as llama.cpp
> L37: - Built-in Web UI for image and video generation

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8088 --> 8475
    line [8120, 8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222, 8241, 8274, 8294, 8312, 8316, 8328, 8339, 8349, 8365, 8374, 8386, 8400, 8415, 8428, 8443]
```

2026-11-25 8,120 → 2026-12-24 8,443（+323）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d0f8697b4b18` · [字段定义](../../DATASET.md)*
