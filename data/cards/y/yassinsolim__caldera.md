# yassinsolim/caldera

⭐ 32 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单二进制、零依赖推理引擎，通过原生 HIP/ROCm 内核在 Linux 与 Windows 上支持 RDNA 2/3/3.5/4 多代 AMD Radeon GPU。提供架构调优的 WMMA 内核、NVFP4 与 sub-4-bit STQ 量化包、投机解码，并内置 web 聊天界面与 OpenAI 兼容 API，支持视频多模态输入（FFmpeg CPU 解码）。模型以 .basalt 打包格式从 Hugging Face 下载。构建需 CMake 与 ROCm 6.3+/AMD HIP SDK，按 gfx 架构选择预设编译。README 含与 Radiance、Strata、llama.cpp 的基准对比文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、零依赖，含 OpenAI 兼容服务器与内置 web UI
- 原生 HIP/WMMA 内核覆盖 RDNA 2/3/3.5/4 多架构（Linux + Windows）
- 支持 NVFP4 与 sub-4-bit STQ 量化包及投机解码
- 支持视频/多模态输入与混合 GPU+DRAM 的 MoE 推理

## 适用场景

- 在没有 CUDA 的 AMD 显卡上本地运行大模型推理
- 在 16 GB VRAM 的 Radeon 卡上装下 35B MoE 模型
- 通过 OpenAI 兼容 API 接入本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L11: - **Native AMD ROCm/HIP backend** across **RDNA 4** (`gfx1201`, `gfx1200`), **RDNA 3.5** (`gfx1151`, `gfx1150`), **
> L45: - **16 GB VRAM and lower-RAM hosts:** Caldera's main advantage today is fitting `Qwen4-35B-A3B` (`STQ-3.000bpw-16GB

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5 --> 34
    line [7, 13, 17, 32]
```

2026-12-19 7 → 2026-12-22 32（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `be6cc0025a22` · [字段定义](../../DATASET.md)*
