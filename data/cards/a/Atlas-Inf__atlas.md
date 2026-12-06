# Atlas-Inf/atlas

⭐ 48 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Atlas-Inf/atlas) · [官网](https://atlasinference.dev) · 组织维护

**为 GB10/Strix Halo 工作站本地运行 LLM 的 Rust 推理引擎**

用纯 Rust 与 CUDA 编写的 LLM 推理引擎，面向 NVIDIA DGX Spark（GB10）与 AMD Strix Halo 工作站，单二进制分发，运行时无 Python 与 PyTorch 依赖，内核以 PTX 形式内置由驱动 JIT。支持 MTP/DSpark 等投机解码、NVMe 权重卸载，提供 OpenAI 与 Anthropic 兼容的 API 端点（流式、工具调用、reasoning traces）。支持 NVIDIA（容器/脚本）与 AMD ROCm（源码编译，Linux/Windows）两条路径，内置按硬件+模型组合定制的内核，AGPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 单二进制，运行时无 Python/PyTorch/nvcc 依赖
- OpenAI 与 Anthropic 兼容 API，支持流式、工具调用与 reasoning traces
- PTX 预编译内核随二进制分发，驱动 JIT 加载
- NVMe direct parallel pread 卸载，在 ~90GB 显存中运行 ~180B MoE 模型

## 适用场景

- 在 DGX Spark 或 Strix Halo 上本地部署并服务大模型
- 为本地推理暴露 OpenAI/Anthropic 兼容端点接入现有工具链
- 在统一内存 APU 上以 ROCm 路径编译运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Atlas is a high-performance, pure Rust & CUDA LLM inference engine purpose-built for prosumer workstations (NVIDIA 
> L33: - **OpenAI & Anthropic Compatible**: Drop-in API endpoint supporting streaming, tool calling, and reasoning traces.
> L113: Strix Halo is a unified-memory APU, so the validated path is the native binary built against ROCm with no containe

## 星数曲线

```mermaid
xychart-beta
    title "Atlas-Inf/atlas 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 35 --> 49
    line [36, 40, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-06 36 → 2026-12-06 48（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8ab1a684f540` · [字段定义](../../DATASET.md)*
