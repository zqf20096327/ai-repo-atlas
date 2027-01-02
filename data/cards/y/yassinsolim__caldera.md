# yassinsolim/caldera

⭐ 242 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单二进制、零依赖 AMD ROCm/HIP 推理引擎，面向 RDNA 2/3/3.5/4 系列 Radeon GPU，提供 OpenAI 兼容 API 服务器与内嵌网页聊天界面。包含架构定制 HIP/WMMA 内核、NVFP4 与亚 4-bit STQ 量化包、投机解码、多模态视频输入（FFmpeg CPU 解码）。Linux 需 CMake/Ninja 及 hipcub/rocprim 头文件从源码构建，Windows 使用 AMD HIP SDK。模型以预打包 .caldera/.basalt 格式从 Hugging Face 获取。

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

- RDNA 2/3/3.5/4 多架构原生 HIP/WMMA 内核，Linux 与 Windows 支持
- 单二进制零依赖，内置 OpenAI 兼容服务器与网页聊天 UI
- NVFP4 与亚 4-bit STQ 量化包，122B MoE 混合 GPU+DRAM 推理
- 投机解码与多模态视觉/视频输入支持

## 适用场景

- 在没有 NVIDIA 显卡的 AMD Radeon GPU 上本地运行 LLM
- 通过 OpenAI 兼容 API 在本地部署推理服务
- 在 16 GB 显存卡上运行 35B MoE 模型
- 对本地模型进行基准测试（basalt-bench）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `59a4fe891751` · [字段定义](../../DATASET.md)*
