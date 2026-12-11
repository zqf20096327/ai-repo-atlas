# Luce-Org/lucebox

⭐ 3,057 · C++ · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD 消费级 GPU 的本地 LLM 推理引擎**

开源推理引擎，面向 AMD Radeon AI PRO R9700 与 Ryzen AI MAX+ 两类芯片，可单卡运行或将两芯片合并为一台推理机：attention/KV cache/ busiest experts 置于 R9700，其余 experts 置于 iGPU。支持投机解码（DFlash2/MTP/DSpark）、分页 attention、连续批处理、PFlash 长提示压缩与 KVFlash。提供 OpenAI Chat Completions/Responses 与 Anthropic Messages API，兼容 Claude Code 等编码 agent。需 Linux + ROCm 7.2，从源码 cmake 编译，另提供 ROCm/CUDA 预构建 Docker 镜像；附 CUDA 构建支持 NVIDIA Volta 起的 GPU。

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

- 双芯片合并调度：R9700 与 Ryzen AI MAX+ 作为一台机器运行
- 投机解码（DFlash2/MTP/DSpark）+ PFlash 长提示压缩 + KVFlash 分页 KV cache
- 提供 OpenAI 与 Anthropic 兼容 API，编码 agent 开箱即连
- HIP 内核针对 RDNA4/RDNA3.5 调优，另有 CUDA 构建支持 NVIDIA

## 适用场景

- 在 AMD 消费级硬件上本地运行 Qwen/DeepSeek 等大模型推理
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 端点
- 多用户并发本地推理服务（分页 attention + 连续批处理）
- 单机组合两款 AMD 芯片运行超出单卡显存的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L33: - OpenAI Chat Completions and Responses, and the Anthropic Messages API
> L200: The server speaks the OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) APIs, so cod

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2998 --> 3062
    line [3003, 3004, 3007, 3011, 3015, 3016, 3018, 3023, 3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3057]
```

2026-11-12 3,003 → 2026-12-11 3,057（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `311c12ae1f9e` · [字段定义](../../DATASET.md)*
