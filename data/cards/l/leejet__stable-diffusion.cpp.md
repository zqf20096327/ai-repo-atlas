# leejet/stable-diffusion.cpp

⭐ 8,274 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 的扩散模型图像/视频生成推理引擎**

基于 ggml 的纯 C/C++ 扩散模型推理实现，工作方式与 llama.cpp 相同；支持 SD/FLUX/Qwen Image/Wan 等大量图像、图像编辑与视频模型，读取 ckpt/safetensors/GGUF 权重并可转换格式，内置 Web UI 与 CLI 两种使用方式，支持 CPU、CUDA、Vulkan、Metal 等后端与 LoRA、ControlNet、PhotoMaker 等组件。项目处于活跃开发期，API 与命令行选项可能频繁变更；模型权重需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C/C++ 实现基于 ggml，无外部依赖，支持 Linux/macOS/Windows/Android
- 支持大量图像、图像编辑与视频模型（SD、FLUX、Qwen Image、Wan 等）
- 内置 Web UI 与 sd-cli 命令行两种生成方式，支持 LoRA/ControlNet/IP-Adapter
- 后端覆盖 CPU（AVX/AVX2/AVX512）、CUDA、Vulkan、Metal、OpenCL、SYCL

## 适用场景

- 在没有 Python 环境的设备上本地生成图像或视频
- 在 CPU 或 Vulkan/Metal 设备上运行扩散模型推理
- 量化/转换模型权重为 GGUF 以降低内存占用

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Diffusion model(SD,Flux,Wan,...) inference in pure C/C++
> L35: - Plain C/C++ implementation based on ggml, working in the same way as llama.cpp
> L103: - Supported backends

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7969 --> 8301
    line [7996, 8006, 8012, 8031, 8045, 8058, 8067, 8081, 8092, 8107, 8111, 8120, 8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222, 8241, 8274, 8274]
```

2026-11-12 7,996 → 2026-12-11 8,274（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c854d4a8e4e2` · [字段定义](../../DATASET.md)*
