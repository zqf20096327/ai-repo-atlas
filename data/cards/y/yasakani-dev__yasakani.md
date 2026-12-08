# yasakani-dev/yasakani

⭐ 194 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/yasakani-dev/yasakani) · 个人维护 · 中文 README

**单卡运行 Qwen/Gemma 大模型的本地推理引擎**

YASAKANI 是在 Windows/Linux 单张 NVIDIA RTX GPU 上本地运行 Qwen3.8-27B、Qwen4-35B-A3B、Inkling-2 Mini 与 Gemma 4 31B 的推理引擎。提供浏览器 GUI（离线聊天、分支对话、附件、代码编辑）及 OpenAI 兼容 API 与 Anthropic Messages API，可接入 Cursor、Claude Code 等工具。采用 4-bit RotG4 KV 编码、DFlash2 投机采样、TP=2 张量并行；支持 Windows CUDA 与 Linux/V100/AMD ROCm HIP 源码构建。开发者注明仅在 RTX 5090 上物理测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API（/v1、/v1/responses）与原生 Anthropic Messages API
- 浏览器端零终端设置，支持完全离线聊天与对话分支
- 4-bit RotG4 KV 编码、DFlash2 投机采样与 2-GPU 张量并行
- 支持 V100（sm_70）与 AMD RDNA3/4 ROCm HIP 源码构建

## 适用场景

- 在本地单卡 GPU 上离线运行指定模型进行对话
- 通过本地 API 接入 Cursor、Cline 等编程工具
- 在 AMD ROCm 或 V100 环境下从源码构建推理引擎

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L12:  * **Unified Python Inference Core, Data-Driven Catalog, CLI/API Unification & Generalized `--parallel` (`python/ya
> L16:  * **Anthropic `/v1/messages`, OpenAI `/v1/responses`, `--seed`, `--steer` & `--suppress-tokens` (#54, #55, #57, #6

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 165 --> 184
    line [166, 180, 183, 183]
```

2026-12-05 166 → 2026-12-08 183（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cdf4a994463f` · [字段定义](../../DATASET.md)*
