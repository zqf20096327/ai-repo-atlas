# scientist42-lab/rooflab

⭐ 7 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/scientist42-lab/rooflab) · [官网](https://scientist42-lab.github.io/rooflab/) · 个人维护

**GPU/CPU 推理工作负载的 roofline 测量与 A/B 基准 CLI**

零依赖的 Python CLI 工具包，用于对 GPU/CPU 工作负载做硬件 roofline 测量、遥 telemetry 采集、spill 审计与统计性 A/B 基准对比，核心子命令（doctor/probe/sass-audit/stats ab/ledger 等）适用于推理、训练、diffusion 与自定义 kernel。内置支持 llama.cpp、vLLM、SGLang、Ollama、MLX 及 OpenAI 兼容端点，覆盖 CUDA、ROCm/Vulkan、Apple Silicon 与 x86/ARM CPU；另附带可选的针对 llama.cpp 的 0-spill CUDA kernel 补丁集（预编译二进制或 4 命令源码构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Python CLI，pip 安装不带任何第三方包
- 覆盖 NVIDIA/AMD/Apple Silicon/CPU 的测量与遥测（SMU/DF、NVML、RAPL 等）
- 附带可选的 llama.cpp 0-spill CUDA kernel 补丁集与回滚脚本
- 记录失败实验（patches/MANIFEST.md、falsifications 子命令）

## 适用场景

- 测量本地/自托管/云 GPU 上 LLM 推理的时间与能耗分布
- 对 llama.cpp/vLLM 等推理引擎做 A/B 基准对比
- 审计 kernel 寄存器 spill 并评估硬件带宽上限
- 在 AMD Strix Halo 等 UMA 平台做 Vulkan vs ROCm 遥测审计

## 场景标签

 · 领域:性能测量/推理基础设施

## 证据(README 行号)

> L9: `rooflab` is a zero-dependency hardware-roofline, telemetry, and statistical A/B benchmarking toolkit for GPU and CP
> L11: The core tooling (`doctor`, `probe`, `cuda-bench layer-probe`, `sass-audit`, `stats ab`, `ledger`) works for any GP
> L17: ### 1. Engine-agnostic Python CLI (zero dependencies, Python 3.10+)

## 星数曲线

```mermaid
xychart-beta
    title "scientist42-lab/rooflab 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-23", "2026-12-24", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-09 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2f19a82e74d3` · [字段定义](../../DATASET.md)*
