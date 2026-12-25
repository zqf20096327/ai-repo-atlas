# leejet/stable-diffusion.cpp

⭐ 8,457 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/leejet/stable-diffusion.cpp) · 个人维护

**纯 C/C++ 的扩散模型本地推理引擎，低显存生成图像/视频**

以单个二进制形式运行扩散模型的推理程序：读取 .ckpt/.pth/Safetensors/GGUF 权重，通过 CLI、内置 Web UI、C API 或 OpenAI 兼容服务器 API 生成图像、图像编辑与视频，并支持放大与修复模型。基于 ggml 实现，无 Python 依赖，支持 CUDA/Vulkan/Metal/OpenCL/SYCL/CPU 后端、多 GPU 拆分、加载时量化与多种推理缓存。提供预编译二进制与源码构建，Docker 镜像可用；README 声明项目处于活跃开发期，API 与命令行选项可能在版本间变动。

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

- 纯 C/C++ 单二进制运行，无 Python/conda/pip 依赖
- 支持 4 GB 或更低显存运行大模型，含 SageAttention、INT8/稀疏注意力等算子优化
- 支持图像、图像编辑、视频、放大修复模型及 LoRA/ControlNet/IP-Adapter 等适配器
- 提供 Web UI、CLI、C API 及 OpenAI 兼容服务器 API，可多 GPU/远程 RPC 拆分

## 适用场景

- 在低显存本地 GPU 或 CPU 上运行扩散模型生成图像
- 用命令行或内置 Web UI 批量生成图片与视频
- 在自己的应用中通过 C API 或兼容 API 嵌入图像生成能力
- 在 Android（Termux）等平台本地运行扩散模型

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3:  Run diffusion models fast, on any GPU, even with 4 GB of VRAM or less.
> L18: - 💾 **Low VRAM**: run large models on 4 GB of VRAM or less, with no manual
> L31: - 🌐 **Built-in Web UI**, CLI, and C API: generate from the browser or the command

## 星数曲线

```mermaid
xychart-beta
    title "leejet/stable-diffusion.cpp 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8107 --> 8488
    line [8138, 8144, 8151, 8156, 8160, 8168, 8179, 8189, 8201, 8208, 8222, 8241, 8274, 8294, 8312, 8316, 8328, 8339, 8349, 8365, 8374, 8386, 8400, 8415, 8428, 8443, 8457]
```

2026-11-26 8,138 → 2026-12-25 8,457（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1beca45821d8` · [字段定义](../../DATASET.md)*
