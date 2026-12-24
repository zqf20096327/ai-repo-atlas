# Luce-Org/lucebox

⭐ 3,090 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD 异构消费级硬件的本地 LLM 推理引擎**

为 AMD R9700（RDNA4）与 Ryzen AI MAX+（RDNA3.5 iGPU）单独或同机组合设计的开源推理引擎，也可通过 CUDA 构建运行在 Volta 之后的 NVIDIA GPU。支持多用户推理、推测解码（DFlash2/MTP/DSpark）、双芯片分层卸载（attention/KV cache 在独显、专家在 iGPU）、页式注意力与连续批处理、前缀缓存、长提示压缩（PFlash）与 KV cache 分页到系统内存（KVFlash）。提供 OpenAI 与 Anthropic 兼容 API，需 Linux + ROCm 7.2+，从源码构建或使用预构建 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双芯片合一：R9700 跑 attention/KV cache/dense 层，iGPU 承载路由专家
- 每个模型支持推测解码，内置各模型启动 profile 自动匹配检测到的 GPU
- OpenAI Chat Completions/Responses 与 Anthropic Messages API 兼容
- PFlash 长提示压缩与 KVFlash 系统内存分页 KV cache

## 适用场景

- 在 R9700 或 Ryzen AI MAX+ 上本地运行 Qwen、DeepSeek 等开源模型
- 多用户并发场景下部署本地推理服务
- 用 128/192 GB 统一内存跑超大 MoE 模型
- 为 agent 场景部署高前缀命中率的本地推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L29: - HIP kernels tuned for RDNA4 (`gfx1201`) and RDNA3.5 (`gfx1151`), plus a CUDA build for NVIDIA

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3024 --> 3096
    line [3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3059, 3061, 3062, 3064, 3066, 3070, 3073, 3074, 3075, 3077, 3090]
```

2026-11-25 3,030 → 2026-12-24 3,090（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92e6b6692e2b` · [字段定义](../../DATASET.md)*
