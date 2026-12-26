# zephel01/Abyss

⭐ 97 · Cuda · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单张消费级 GPU 运行 50-280 GB MoE 大模型的本地推理引擎**

Abyss 是面向单机的 MoE 大模型推理引擎，采用专家分层驻留策略：常用专家放 VRAM、次常用放钉住的 RAM、其余放 NVMe SSD，随对话动态搬运，使超过显存容量的模型以可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考与工具调用。以 setup 脚本一键完成环境检查、编译、模型下载与校验，MIT 许可，是 Project Maya 的分叉。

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

- 专家按 VRAM/RAM/NVMe SSD 三级分层驻留并动态调度
- 提供 OpenAI/Anthropic 兼容 API 与浏览器聊天
- setup 脚本按 GPU+RAM 规模自动匹配量化文件并校验 SHA-256
- 支持 CUDA、ROCm/HIP 与 DGX Spark（ARM64）

## 适用场景

- 在没有大显存的家用 PC 上本地运行超大 MoE 模型
- 本地起 OpenAI 兼容 API 供自己的应用调用
- 按自己的 GPU/内存规格选择预量化 GGUF 一键部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L103: ../Abyss-tools/abyss.sh start                         # → http://127.0.0.1:8082/

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 101
    line [50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 97]
```

2026-11-27 50 → 2026-12-26 97（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8967bfb9203e` · [字段定义](../../DATASET.md)*
