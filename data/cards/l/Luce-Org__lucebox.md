# Luce-Org/lucebox

⭐ 3,077 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD 消费级硬件的本地 LLM 推理引擎**

Lucebox 是一个开源推理引擎服务器，为 AMD Radeon AI PRO R9700 与 Ryzen AI MAX+ 395/495（单芯片或同机双芯片）提供本地推理运行时，也提供 NVIDIA CUDA 构建。它运行 Qwen、DeepSeek、Mistral 5 Nano、MOSS-Image 等模型的 GGUF 权重，支持推测解码、分页注意力、连续批处理、前缀缓存、PFlash 长提示压缩与 KVFlash 内存分级。对外提供 OpenAI 与 Anthropic 兼容 API，监听 8080 端口，编码 agent 可直连。需 Linux + ROCm 7.2+，从源码编译或使用预构建 Docker 镜像。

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

- 双芯片协同：R9700 承担 attention/KV cache，iGPU 承载路由专家
- OpenAI Chat Completions/Responses 与 Anthropic Messages API 兼容服务
- 支持推测解码（DFlash2/MTP/DSpark）、分页注意力与连续批处理
- 提供 ROCm 与 CUDA 两种构建及预构建 Docker 镜像

## 适用场景

- 在 R9700/Ryzen AI MAX+ 上本地运行 Qwen、DeepSeek 等开源模型
- 让 Claude Code、Codex 等编码 agent 连接本地推理服务
- 单机同时服务多名用户的本地推理部署
- 处理超长提示的本地推理场景（PFlash/KVFlash）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L33: - OpenAI Chat Completions and Responses, and the Anthropic Messages API
> L223: The server speaks the OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) APIs, so cod

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3019 --> 3082
    line [3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3059, 3061, 3062, 3064, 3066, 3070, 3073, 3074, 3075, 3077]
```

2026-11-24 3,024 → 2026-12-23 3,077（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `87b89f89ec7a` · [字段定义](../../DATASET.md)*
