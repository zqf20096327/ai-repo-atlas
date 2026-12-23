# A-z-i-z-z/qwen4-strata-studio

⭐ 7 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/A-z-i-z-z/qwen4-strata-studio) · 个人维护

**在 8 GB 显存桌面以 262K 上下文运行 Qwen4-35B 并附 WebUI**

将 Qwen4-35B-A3B MoE 模型在 8 GB VRAM / 32 GB RAM 桌面运行的本地工作台：通过 GSQ-RCO IQ3_XXS 量化将 MoE 专家放入系统内存、Q8_0 Engram 表直接从 NVMe 流式读取、Dec 7 MTP 投机解码与 CPU 视觉塔（0 VRAM 占用）四项配置组合，附实测基准数据与复现脚本。配套零 npm 依赖的 Pi Agent Studio WebUI，提供 17 个 agent 工具、7 个技能与上下文档位切换。需 Windows + NVIDIA CUDA 环境并从源码编译 Strata 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 262K 上下文档位在 RTX 4060 8 GB 上实测 95.8–105.4 tok/s 解码（短提示）
- MTP 投机解码实测带来 +35% 至 +44% 加速（75–84% draft acceptance）
- CPU 视觉塔以 6 线程编码图像（1.26 s/张）且不占用 VRAM
- 零依赖 WebUI 含 17 个工具、6 种 agent 模式与沙盒化 HTML/SVG/Mermaid 预览

## 适用场景

- 在主流 8 GB 显存桌面本地运行 35B MoE 模型进行编码与长上下文任务
- 为本地 LLM 部署方案生成可复现的基准测试数据与图表
- 通过 Pi coding agent 对本地代码库执行工具调用型开发任务

## 场景标签

`模型量化` `编码 Agent` `模型评测` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L26: **Qwen4 Strata Studio** combines four carefully measured engineering choices into one reproducible local workbench:
> L107: ## Quick Start (Windows + NVIDIA CUDA)
> L113: - **Tools:** Windows 11, Visual Studio 2022 (C++ Desktop workload), CUDA Toolkit, CMake ≥ 3.28, Ninja, Python 3.10

## 星数曲线

```mermaid
xychart-beta
    title "A-z-i-z-z/qwen4-strata-studio 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-10 6 → 2026-12-23 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `899c95759445` · [字段定义](../../DATASET.md)*
