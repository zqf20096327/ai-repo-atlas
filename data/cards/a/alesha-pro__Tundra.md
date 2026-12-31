# alesha-pro/Tundra

⭐ 448 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alesha-pro/Tundra) · 个人维护

**面向 Ampere GPU 的本地 LLM 推理引擎**

针对 NVIDIA Ampere（sm_86/sm_80）GPU 的 LLM 推理引擎，读取标准 GGUF 权重，提供内置 WebUI 聊天与 OpenAI/Anthropic 兼容的 /v1 API；支持张量并行跨 1-4 卡、RAM/NVMe 专家卸载以运行超出显存的模型、提示缓存、工具调用、视觉与 --cvec 响应引导。预构建包面向 Linux 与 Windows x86_64，Windows ZIP 内含 CUDA 12.8 运行时；A100 需用 ampere-80 预设自行构建。MIT 许可。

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

- CUDA 12.8 内核面向 sm_86/sm_80，支持 --tp 2/--tp 4 张量并行
- --offload ram/nvme 将专家流式卸载，运行超出显存的模型
- OpenAI/Anthropic 兼容 /v1 API，视觉、提示缓存、工具调用默认开启
- Linux/Windows 预构建包，MIT 许可

## 适用场景

- 在已有的 RTX 30 系/A6000/A100 上本地运行 GGUF 模型
- 通过 OpenAI 兼容 API 接入现有客户端应用
- 用多卡张量并行或 NVMe 卸载运行大参数 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ampere-first LLM inference engine.
> L12: **Run fast local models on the NVIDIA Ampere GPUs you already own, on Linux and Windows.** Load standard GGUF weigh
> L18: - **Chat or build an app.** Switch between Arctic Light and Polar Night in the WebUI, or connect through the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/Tundra 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 40 --> 485
    line [77, 380, 448]
```

2026-12-28 77 → 2026-12-31 448（+371）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f66736a87773` · [字段定义](../../DATASET.md)*
