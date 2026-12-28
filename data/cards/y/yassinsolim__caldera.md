# yassinsolim/caldera

⭐ 114 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与服务器**

从 Basalt 分支而来的单文件、零依赖 AMD ROCm/HIP 推理引擎，同时提供 OpenAI 兼容 API 服务器和内嵌 Web 聊天 UI，面向 Linux 与 Windows 上的 AMD Radeon GPU（RDNA 2/3/3.5/4）。提供架构定制 HIP/WMMA 内核、NVFP4 与亚 4-bit STQ 量化包、混合 GPU+DRAM 推理和投机解码；模型包以 .caldera/.basalt 格式从 Hugging Face Collection 分发，支持视觉/视频输入。需从源码经 CMake 构建构建。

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

- 单文件零依赖二进制，含 OpenAI 兼容服务器与内嵌 Web 聊天 UI
- RDNA 2/3/3.5/4 多架构原生 HIP/WMMA 内核支持（Linux + Windows）
- NVFP4 与亚 4-bit STQ 量化包，16 GB 卡上 2.6x-3.0x 降低主机 DRAM 占用（README 自述基准）
- 支持 MoE 混合 GPU+DRAM 推理与投机解码，多模态视频输入经 FFmpeg CPU 解码

## 适用场景

- 在 AMD Radeon 消费级显卡上本地运行大模型推理
- 为 16 GB 显存的 RDNA 3/4 显卡选择低 DRAM 占用的量化模型包
- 通过 OpenAI 兼容 API 在本地部署推理服务并搭配内置聊天界面

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L13: - **Native AMD ROCm/HIP backend** across **RDNA 4** (`gfx1201`, `gfx1200`), **RDNA 3.5** (`gfx1151`, `gfx1150`), **
> L57: The fastest way to build for your local GPU (auto-detects your `gfx*` target via `rocminfo`):

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 124
    line [7, 13, 17, 32, 36, 40, 43, 48, 77, 114]
```

2026-12-19 7 → 2026-12-28 114（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea930dd6e503` · [字段定义](../../DATASET.md)*
