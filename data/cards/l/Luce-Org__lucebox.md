# Luce-Org/lucebox

⭐ 3,070 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD 消费级 GPU 的本地 LLM 推理引擎**

Lucebox 是一个开源推理引擎，为 AMD Radeon AI PRO R9700 与 Ryzen AI MAX+ 395/495 设计，两块芯片可单独或在同一台机器中协同（注意力/KV cache 在独显、路由专家在 iGPU）。支持 Qwen 3.8、DeepSeek V4/V4.1、MOSS-Image 等模型，提供 DFlash/DSpark/MTP 投机解码、Paged attention 与 continuous batching、PFlash 长提示压缩、KVFlash KV cache 分页到系统内存等机制。提供 OpenAI 与 Anthropic 兼容 API，通过 cmake 源码编译或 Docker 镜像运行，需 Linux 与 ROCm 7.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双芯片协同：R9700 与 Ryzen AI MAX+ 组成一台推理机
- 投机解码（DFlash2/MTP/DSpark）应用于所有支持模型
- PFlash 长提示压缩与 KVFlash KV cache 系统内存分页
- 兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages API

## 适用场景

- 在 AMD 消费级显卡上本地运行大模型推理服务
- 为 Claude Code、Codex 等编码 agent 提供本地模型后端
- 用一台机器同时跑大上下文与图像生成模型

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L5:  Fast local inference for heterogeneous consumer hardware

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3011 --> 3075
    line [3016, 3018, 3023, 3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3059, 3061, 3062, 3064, 3066, 3070]
```

2026-11-19 3,016 → 2026-12-18 3,070（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4248c43211a0` · [字段定义](../../DATASET.md)*
