# yassinsolim/caldera

⭐ 48 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单二进制、零依赖 AMD ROCm/HIP 推理引擎，为 RDNA 2/3/3.5/4 各代 Radeon GPU 提供原生 HIP/WMMA 内核，支持 Linux 与 Windows。提供 OpenAI 兼容 API 服务器、内置网页聊天 UI、多模态视觉与视频输入（FFmpeg CPU 解码）、投机解码与 NVFP4/亚 4-bit STQ 量化格式。通过 git clone 源码并经 CMake 构建安装，模型以预打包的 .basalt 格式从 Hugging Face 集合获取。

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

- RDNA 2/3/3.5/4 多架构原生 HIP/WMMA 内核，Linux + Windows
- 单二进制零依赖，内置 OpenAI 兼容服务器与网页聊天 UI
- 支持 NVFP4 与亚 4-bit STQ 量化包，16 GB 卡全 VRAM 运行 35B-A3B MoE
- 支持多模态视觉与视频输入（FFmpeg CPU 帧解码）

## 适用场景

- 在没有 CUDA 的 AMD Radeon 显卡上本地运行大语言模型
- 通过 OpenAI 兼容 API 将本地 GPU 接入现有应用
- 在 16 GB 显存消费级卡上运行 35B MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L11: ## What Caldera Adds Over Upstream

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 52
    line [7, 13, 17, 32, 36, 40, 43, 48]
```

2026-12-19 7 → 2026-12-26 48（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `133da1e3e6a2` · [字段定义](../../DATASET.md)*
