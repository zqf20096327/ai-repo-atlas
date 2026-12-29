# V3sr/chonk.cpp

⭐ 382 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/V3sr/chonk.cpp) · [官网](https://huggingface.co/collections/V3sr/chonkcpp-verified-single-gpu-moe-packs-6b2c3c4862fe30a887bae8be) · 个人维护

**单卡 GPU 上运行稀疏 MoE GGUF 模型的本地推理引擎**

chonk.cpp 是面向单块 NVIDIA GPU（及 Vulkan 后端）的稀疏 MoE 推理引擎，读取标准 GGUF 模型文件：把高频专家常驻 VRAM，其余专家从系统内存或 NVMe 按需加载，并支持投机解码草稿模型。提供 Windows/Linux 预编译安装脚本与手动安装包，附带 chonk run/serve/doctor 启动器与 HTTP 服务（默认 8080 端口）。要求 64 位 Python 3.10+ 与支持 AVX2/FMA/F16C/BMI2 的 x86-64 CPU；Ling-3.3-flash 与 --engine 选项在二进制发布前需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 稀疏 MoE 路由：高频专家驻留 VRAM，其余从系统内存或 NVMe 加载
- 支持投机解码草稿（DFly2.1/MTP/DSpark/DFlash2），最多 16 个草稿槽位
- CUDA 与 Vulkan 双后端，--engine 可选 native CUDA 或 llama 引擎
- 预编译 Windows/Linux 安装器，含 SHA-256 校验与 chonk doctor 自检

## 适用场景

- 在单张消费级显卡上本地运行 220B 级稀疏 MoE 模型
- 通过 HTTP 服务端口向客户端提供本地推理
- 用 GGUF 量化与草稿模型调优本地解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: chonk.cpp v2.4.1 measurements: sparse MoE inference on one NVIDIA GPU with standard GGUFs. Cold decode with unpruned
> L3: chonk.cpp runs sparse MoE models on a single GPU. It keeps frequently used experts in VRAM and loads the rest from s
> L46: `--engine auto|cuda-native|llama` selects the inference engine. The default, `auto`, routes all MoEs and all Vulkan

## 星数曲线

```mermaid
xychart-beta
    title "V3sr/chonk.cpp 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 364 --> 383
    line [365, 375, 382, 382]
```

2026-12-26 365 → 2026-12-29 382（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ea0419320d41` · [字段定义](../../DATASET.md)*
