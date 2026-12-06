# zephel01/Abyss

⭐ 61 · Cuda · MIT · 推送 2026-12-05 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单张消费级 GPU 运行 50-280 GB MoE 大模型的本地推理引擎**

在单台 PC 上运行大型 MoE 模型的推理引擎：将常用专家保留在 VRAM、次常用放在锁定内存、其余放在 NVMe SSD，并随对话按需搬运，使超过显存容量的模型以可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考与工具调用，全部本地运行。Windows 与 Linux 可用，支持 NVIDIA CUDA、AMD ROCm/HIP 与 DGX Spark；无编译器时可下载预编译引擎（RTX 30/40/50）。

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

- 专家分层存储于 VRAM/内存/NVMe SSD 并按需调度
- 提供 OpenAI 与 Anthropic 兼容 API 及浏览器聊天
- 按 GPU 显存+内存组合提供预量化 GGUF 文件与一键 setup 脚本
- 支持 CUDA、ROCm/HIP 与 DGX Spark (aarch64/sm_121)

## 适用场景

- 在没有大显存显卡的个人电脑上本地运行大型 MoE 模型
- 本地起服务后用 OpenAI 兼容接口接入自己的应用
- 在 DGX Spark 上运行 Qwen/GLM/DeepSeek 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L21: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L137: |OS|Linux (tested on Ubuntu); Windows 11, run by users (`setup-deepseek.bat`; RTX 4090 with DeepSeek V4 Flash 0731

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 35 --> 63
    line [37, 38, 39, 40, 41, 42, 43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61]
```

2026-11-10 37 → 2026-12-06 61（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `111363528193` · [字段定义](../../DATASET.md)*
