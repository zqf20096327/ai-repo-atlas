# miladinovst/Quanta

⭐ 7 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/miladinovst/Quanta) · [官网](https://miladinovst.github.io/Quanta/) · 个人维护

**检测本机硬件可运行哪些 AI 模型并估算显存与速度**

面向 Windows 的本地离线工具，检查本机硬件（CPU/GPU/内存/NPU/存储）能运行哪些 AI 模型，读取 GGUF、Safetensors、ONNX 等模型格式并计算显存/内存需求，输出六级兼容性判定与 tok/s 估算区间。通过 HTTP Range 只取 256KB 头即可检查 Hugging Face 远程模型。内置可取消的 CPU/GPU/磁盘基准测试用于校准估算，并可生成 llama-cli、llama-server、Ollama Modelfile 配置。v1.0.0 仅支持 Windows 10/11 x64，Linux/macOS 为规划项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零执行解析 GGUF/Safetensors/ONNX/GPTQ/AWQ/EXL2，拒绝不安全的 pickle 文件
- 远程 Hugging Face GGUF 检查只取 256KB 头，不下载完整权重
- 原生硬件检测含 SIMD 指令集、多 GPU、NPU 与推理后端状态区分
- 920KB 便携单文件、零第三方依赖、静态链接 CRT

## 适用场景

- 下载大模型前先确认本机显存/内存是否够用
- 对比不同量化方案在本机的显存占用
- 生成可直接复制的 llama.cpp / Ollama 运行配置

## 场景标签

 · 领域:AI 工具/硬件兼容性

## 证据(README 行号)

> L26: **Quanta** is the **"Can You Run It?"** utility for artificial intelligence models. It tells you which AI models yo
> L31: - **`quanta_core`**: Modular static C17/C++23 library (CPUID/SMBIOS/DXGI/NVML/SetupAPI hardware detection, zero-exe

## 星数曲线

```mermaid
xychart-beta
    title "miladinovst/Quanta 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-11-29 7 → 2026-12-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `88859d1d8d3d` · [字段定义](../../DATASET.md)*
