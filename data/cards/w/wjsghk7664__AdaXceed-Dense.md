# wjsghk7664/AdaXceed-Dense

⭐ 4 · Cuda · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wjsghk7664/AdaXceed-Dense) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护 · 中文 README

**面向 RTX 40 系（sm_89）GPU 的本地 LLM 推理引擎**

原生 C++20/CUDA 推理引擎，专门针对 NVIDIA Ada Lovelace（sm_89）GPU 构建，覆盖消费级 RTX 40 系（4060-4090）与工作站级 RTX 6000 Ada/L40S。通过 Ada-Dual-8 微架构实现 NVFP4→FP8 QMMA 与 AdaPair-S8 Direct-IMMA，运行 NVFP4、FITQ、VTQ 及全部 30 种 GGUF 格式，支持 Dense 与视觉语言模型，提供 DFlash 无损投机解码、原生视觉与工具调用、分页 KV 缓存与三路混合卸载。调度决策由运行时 CUDA 遥测驱动，不依赖 GPU 型号名匹配。Linux 从源码构建，Windows 提供预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NVFP4、NVFP4+VTQ、FITQ 1.0 及全部 30 种 GGML GGUF 格式
- DFlash/DFlash-2 无损投机解码与原生视觉、工具调用
- 运行时遥测驱动的自适应调度，零 GPU 型号字符串匹配
- 覆盖 Llama、Qwen、Gemma、Mistral、Phi、DeepSeek-R1-Distill 等模型家族

## 适用场景

- 在 RTX 4060 Ti 16GB 等消费级显卡上全显存运行 30B 级量化模型
- 本地部署 Dense/VLM 模型并对外提供推理服务
- 在 Windows WDDM 或 Linux 环境运行 FP4 量化检查点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **AdaXceed-Dense (`adx`)** is a native C++20/CUDA inference engine engineered specifically for **NVIDIA Ada Lovelac
> L14: Built around the **`Ada-Dual-8`** microarchitecture (**`AdaPair-S8` Direct-IMMA** for `VTQ`/`FITQ` + **Zero-Scratch
> L53: Requires **CUDA Toolkit 12.x / 13.x**, **CMake 3.24+**, **Ninja**, and a **C++20 compiler** (GCC 13+ / Clang 16+ or

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/AdaXceed-Dense 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46c23068b765` · [字段定义](../../DATASET.md)*
