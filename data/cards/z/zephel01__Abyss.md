# zephel01/Abyss

⭐ 88 · Cuda · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护 · 中文 README

**单张消费级 GPU 运行 50-280GB MoE 大模型的推理引擎**

面向单机的 MoE 大模型推理引擎：将常用专家置于显存、次常用置于锁定的内存、其余放 NVMe SSD，按会话需要在层级间调度，使超出显存的模型可运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考与工具调用，全部本地运行。setup 脚本检查硬件、安装 Python 依赖、编译引擎（可下载预编译版）、下载并校验模型；MIT 许可，支持 Linux/Windows 11 与 NVIDIA、AMD ROCm/HIP 及 DGX Spark。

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

- 专家分层放置于 VRAM、RAM 与 NVMe SSD 并按需调度
- 浏览器聊天与 OpenAI/Anthropic 兼容 API，含思考与工具调用
- 按 GPU/RAM 规格提供命名量化的官方 GGUF，一条命令完成设置
- 支持 CUDA、ROCm/HIP 与 DGX Spark（GB10/ARM64）

## 适用场景

- 在单张 12-32GB 显存的消费级 GPU 上本地运行超显存容量的 MoE 模型
- 本地起 OpenAI 兼容 API 供应用接入
- 在无网络依赖的机器上运行聊天与工具调用服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L143: |GPU|NVIDIA: RTX 5090 32 GB and RTX 3090 measured, DGX Spark (GB10); a V100 (sm_70) is reported to build from sour

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 37 --> 92
    line [41, 42, 43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 88]
```

2026-11-21 41 → 2026-12-20 88（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `566a8c8cb36b` · [字段定义](../../DATASET.md)*
