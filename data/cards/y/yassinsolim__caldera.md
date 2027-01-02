# yassinsolim/caldera

⭐ 216 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单二进制、零依赖推理引擎，通过原生 HIP/ROCm 后端在 AMD Radeon GPU（RDNA 2/3/3.5/4）上运行 LLM，支持 Linux 与 Windows。提供 OpenAI 兼容 API 服务器与内嵌 web 聊天 UI，附带 basalt-bench 基准工具与推测解码；模型以 .caldera/.basalt 预打包格式从 Hugging Face 集合下载。面向在 Radeon 卡上做本地推理的开发者；需从源码以 CMake（3.30+、Ninja）构建，依赖 ROCm/HIP SDK。README 含与 Strata、Radiance、llama.cpp 的对比基准与已知问题变通方案。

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

- 原生 HIP/WMMA 内核覆盖 RDNA 2/3/3.5/4 多架构
- OpenAI 兼容服务器与内嵌 web 聊天 UI，单二进制零依赖
- 预打包 .caldera 模型格式，向后兼容 .basalt
- 支持多模态视觉/视频输入（FFmpeg CPU 解码）与推测解码

## 适用场景

- 在 AMD Radeon 显卡上本地运行 LLM 并通过 API 服务
- 在 16 GB 显存卡片上运行 35B MoE 量化模型
- 对 RDNA 2 老 Radeon 卡做 HIP 后端推理

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L7: Forked from Basalt, with custom HIP/WMMA kernels, RDNA 2/3/3.5/4 multi-architecture support, calibrated NVFP4 and su
> L13: - **Native AMD ROCm/HIP backend** across **RDNA 4** (`gfx1201`, `gfx1200`), **RDNA 3.5** (`gfx1151`, `gfx1150`), **

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 236
    line [7, 13, 17, 32, 36, 40, 43, 48, 77, 114, 163, 193, 216, 216]
```

2026-12-19 7 → 2027-01-02 216（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `76b3dd367268` · [字段定义](../../DATASET.md)*
