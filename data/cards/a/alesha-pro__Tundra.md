# alesha-pro/Tundra

⭐ 471 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/alesha-pro/Tundra) · 个人维护

**面向 Ampere GPU 的本地 LLM 推理引擎，加载 GGUF 提供 OpenAI 兼容 API**

针对 NVIDIA Ampere（sm_86/sm_80）GPU 的本地推理引擎：加载标准 GGUF 权重，在 RTX 30 系、RTX A6000 或 A100 上运行；支持 --offload ram/nvme 将超出显存的专家权重流式加载，--tp 2/4 做多卡张量并行；内置 WebUI，并通过 OpenAI/Anthropic 兼容的 /v1 API 对接外部应用，默认启用视觉、prompt 缓存、工具调用与 thinking；提供 --cvec 响应转向与预构建的 Linux/Windows 包。要求 CUDA 12.8 运行库、Python 3.10+ 与匹配驱动，A100 需自行按 sm_80 预设构建。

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

- GGUF 权重加载，支持 RAM/NVMe offload 运行超出显存的模型
- --tp 2/4 原生张量并行，支持单机多卡
- OpenAI/Anthropic 兼容 /v1 API 与内置 WebUI，视觉/工具调用/思考默认开启
- --cvec 响应转向向量机制

## 适用场景

- 在已有 RTX 30 系/A6000/A100 卡上本地运行 GGUF 模型
- 显存不足时通过 RAM/NVMe offload 运行更大 MoE 模型
- 为 OpenAI 兼容客户端提供本地推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Run fast local models on the NVIDIA Ampere GPUs you already own, on Linux and Windows.** Load standard GGUF weigh
> L17: - **Run models larger than your VRAM.** Keep frequently used experts on the GPU and stream the rest from system RAM
> L18: - **Chat or build an app.** Switch between Arctic Light and Polar Night in the WebUI, or connect through the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/Tundra 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 510
    line [77, 380, 448, 471]
```

2026-12-28 77 → 2027-01-01 471（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b131411c9965` · [字段定义](../../DATASET.md)*
