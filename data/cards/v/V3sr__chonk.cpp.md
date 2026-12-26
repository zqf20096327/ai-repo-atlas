# V3sr/chonk.cpp

⭐ 365 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/V3sr/chonk.cpp) · [官网](https://huggingface.co/collections/V3sr/chonkcpp-verified-single-gpu-moe-packs-6b2c3c4862fe30a887bae8be) · 个人维护

**单 GPU 稀疏 MoE GGUF 本地推理引擎，附预编译包**

面向 NVIDIA 单卡的稀疏 MoE 推理引擎：读取标准 GGUF，将热门专家常驻显存、其余从系统内存或 NVMe 按需流式加载，支持 CUDA 与 Vulkan 后端，并配推测解码草稿模型。目标模型库覆盖 12–96 GB 显存的 GPU，收录 Hy4.1-flash (220B)、NemoChonk-95B、GLM-5.4 (754B)、Qwen4-35B-A3B 等系列及视觉 projector。提供 Windows/Linux 预编译安装脚本与 SHA-256 校验，也可手动解压归档用 Python 启动器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 热专家驻留显存、冷专家从内存/NVMe 流式加载的单卡 MoE 推理
- 支持 CUDA 与 Vulkan 两种后端及推测解码草稿（DFly2.1/DFlash2/MTP）
- 提供 Windows PowerShell 与 Linux 安装脚本，含 SHA-256 校验
- 支持视觉 projector 与 --mmproj-on-demand 等显存管理选项

## 适用场景

- 在单张消费级 NVIDIA GPU 上运行超过显存容量的 MoE 大模型
- 本地部署 GGUF 量化模型并起一个 HTTP 服务（端口 8080 健康检查）
- 用推测解码草稿提升本地生成速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: chonk.cpp v2.4.2: sparse MoE inference on one NVIDIA GPU with standard GGUFs. Cold decode with unpruned routing on V
> L3: **chonk.cpp runs sparse MoE models on a single GPU.** It keeps hot experts in VRAM and streams the rest from system 
> L64: Run your own GGUF with `chonk serve MODEL.gguf` or `chonk -hf OWNER/REPO:QUANT`. Browse the hosted packs and checks


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d2a6f2b68193` · [字段定义](../../DATASET.md)*
