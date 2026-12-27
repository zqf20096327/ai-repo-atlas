# V3sr/chonk.cpp

⭐ 382 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/V3sr/chonk.cpp) · [官网](https://huggingface.co/collections/V3sr/chonkcpp-verified-single-gpu-moe-packs-6b2c3c4862fe30a887bae8be) · 个人维护

**单卡运行稀疏 MoE GGUF 模型的推理引擎**

在单块 NVIDIA GPU 上运行稀疏 MoE 架构的标准 GGUF 模型：把高频使用的专家保留在 VRAM，其余专家从系统内存或 NVMe 按需加载，配合投机解码草稿模型。支持 CUDA 与 Vulkan 两种后端，v2.4.2 起可在 cuda-native 与 llama 引擎间选择。提供 Windows/Linux 预编译安装脚本、`chonk doctor` 安装检查、HTTP 服务（端口 8080）与多模型别名启动命令。要求 64 位 Python 3.10+ 与支持 AVX2/FMA/F16C/BMI2 的 x86-64 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 专家保留在 VRAM、其余从系统 RAM/NVMe 加载的稀疏 MoE 推理
- CUDA 与 Vulkan 双后端，二进制内含 CUDA runtime
- 投机解码草稿（DFly2.1/MTP/DFlash2/DSpark）最多 16 个 draft 槽位
- 安装脚本带 SHA-256 校验，`chonk doctor` 环境检查

## 适用场景

- 在单张消费级显卡上本地运行大型 MoE 模型
- 为本地模型启动 HTTP 推理服务
- 用草稿模型加速 GGUF 模型解码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: chonk.cpp v2.4.1 measurements: sparse MoE inference on one NVIDIA GPU with standard GGUFs. Cold decode with unpruned
> L3: chonk.cpp runs sparse MoE models on a single GPU. It keeps frequently used experts in VRAM and loads the rest from s
> L46: In this staging checkout, `--engine auto|cuda-native|llama` selects the inference engine. The default, `auto`, rout

## 星数曲线

```mermaid
xychart-beta
    title "V3sr/chonk.cpp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 364 --> 376
    line [365, 375]
```

2026-12-26 365 → 2026-12-27 375（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ba4b8017e1f0` · [字段定义](../../DATASET.md)*
