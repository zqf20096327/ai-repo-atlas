# yassinsolim/caldera

⭐ 114 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单二进制、零依赖 AMD ROCm/HIP 推理引擎，支持 RDNA 2/3/3.5/4 多架构 Radeon GPU，内置自研 HIP/WMMA 内核、NVFP4 与 sub-4-bit STQ 量化打包，并提供 OpenAI 兼容 API 服务器与嵌入式网页聊天界面。支持多模态视觉/视频输入（FFmpeg CPU 解码）、推测解码与 GPU+DRAM 混合推理。预打包模型发布在 Hugging Face Collection；Linux 从源码用 CMake 构建，Windows 使用 AMD HIP SDK。面向拥有 AMD 显卡、希望在本地运行大模型的用户。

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

- 单二进制、零依赖，内置 OpenAI 兼容服务器与网页聊天 UI
- RDNA 2/3/3.5/4 多架构原生 HIP/WMMA 内核（Linux + Windows）
- NVFP4 与 sub-4-bit STQ 量化打包，16 GB 显卡可完整载入 35B MoE
- 支持多模态视觉/视频输入与 GPU+DRAM 混合推理

## 适用场景

- 在没有 NVIDIA 显卡的 AMD Radeon 机器上本地运行大模型
- 通过 OpenAI 兼容 API 接入本地模型服务
- 在 16 GB 显存显卡上运行 35B MoE 模型
- 通过网页界面对模型进行视觉/视频多模态问答

## 场景标签

`推理引擎` `模型量化` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L83: ./build/bin/basalt serve models/Qwen4-35B-A3B-STQ-3.000bpw-16GB.caldera --port 8080

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 11 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 124
    line [7, 13, 17, 32, 36, 40, 43, 48, 77, 114, 114]
```

2026-12-19 7 → 2026-12-29 114（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5d387979cbb0` · [字段定义](../../DATASET.md)*
