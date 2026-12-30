# alesha-pro/Tundra

⭐ 380 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/alesha-pro/Tundra) · 个人维护

**面向 Ampere GPU 的本地 LLM 推理引擎**

针对 NVIDIA Ampere（sm_86/sm_80）GPU 调优的本地 LLM 推理引擎，读取标准 GGUF 权重，支持单卡及 2/4 卡张量并行，可通过 --offload ram/nvme 把专家权重流式放到内存或 NVMe 以运行超出显存的模型。提供内置 WebUI 与 OpenAI/Anthropic 兼容的 /v1 API，默认开启视觉、提示缓存、工具调用与思考，支持 --cvec 响应引导。提供 Linux/Windows 预编译包，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 12.8 内核针对 sm_86/sm_80 编译，提供 Linux/Windows 预编译包
- --offload ram/nvme 支持运行超出显存的模型，--tp 2/4 多卡张量并行
- OpenAI/Anthropic 兼容 /v1 API 与内置 WebUI，视觉/提示缓存/工具调用/思考默认开启
- --cvec 支持响应方向引导，附多个模型的 abliterated/uncensored 配置

## 适用场景

- 在已有的 RTX 30 系/A6000/A100 上本地运行大模型
- 显存不够时用内存或 NVMe offload 跑更大模型
- 给 OpenAI 兼容客户端提供本地推理后端
- 多卡（2/4 张 RTX 3090）并行推理大 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ampere-first LLM inference engine.
> L12: **Run fast local models on the NVIDIA Ampere GPUs you already own, on Linux and Windows.** Load standard GGUF weigh
> L18: - **Chat or build an app.** Switch between Arctic Light and Polar Night in the WebUI, or connect through the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/Tundra 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 47 --> 410
    line [77, 380]
```

2026-12-28 77 → 2026-12-30 380（+303）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cd67b58adadc` · [字段定义](../../DATASET.md)*
