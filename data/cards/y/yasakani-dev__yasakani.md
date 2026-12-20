# yasakani-dev/yasakani

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/yasakani-dev/yasakani) · 个人维护

**在 Windows/Linux 单卡上本地运行 Qwen3.8 等大模型的推理引擎**

YASAKANI 是一个本地 LLM 推理引擎，在装有 NVIDIA RTX GPU 的 Windows 或 Linux PC 上运行 Qwen3.8-27B、Qwen4-35B-A3B，并实验性支持 Inkling-2 Mini 与 Gemma 4 31B。提供浏览器 GUI（离线聊天、分支对话、诊断、附件、代码编辑）与 OpenAI 兼容 API（127.0.0.1:8765/v1），可接入 Cursor、Cline、Roo Code、Claude Code、Continue 等编码工具。采用 4-bit RotG4 KV 量化，支持 2-GPU TP=2、Windows CUDA 预构建二进制及 Linux/V100/AMD ROCm HIP 源码构建；开发者仅在 RTX 5090 上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 供 Cursor/Cline/Claude Code 等工具接入
- 4-bit RotG4 KV 量化，单块 RTX GPU 运行 27B/35B 模型
- 支持 2-GPU TP=2 张量并行与 Windows CUDA 构建、Linux/V100/AMD ROCm HIP 源码构建
- 零终端浏览器设置，完全离线的聊天/分支对话/诊断 GUI

## 适用场景

- 在本地 Windows/Linux PC 上离线运行并对话大模型
- 为 Cursor、Cline 等编码代理提供本地 OpenAI 兼容 API 后端
- 在 AMD ROCm / V100 环境从源码构建推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # YASAKANI
> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L21:  * **AMD RDNA 4 (`gfx12`) Qwen4 2× Prompt-Reading & Decode Speedup (#72, `@avocadori`)**: Adds RDNA 4 (`YSKN_HIP_RD

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 162 --> 217
    line [166, 180, 183, 194, 204, 207, 208, 209, 211, 213, 213]
```

2026-12-05 166 → 2026-12-20 213（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3c06e0144195` · [字段定义](../../DATASET.md)*
