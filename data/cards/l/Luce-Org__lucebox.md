# Luce-Org/lucebox

⭐ 3,075 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD R9700 与 Ryzen AI MAX+ 等消费级硬件的本地推理引擎**

Lucebox 是开源推理引擎，为 AMD R9700（RDNA4）与 Ryzen AI MAX+（RDNA3.5 iGPU）单独或双芯片协同运行而构建，另提供 CUDA 构建支持 NVIDIA GPU。支持 Qwen、DeepSeek、Mistral 5 Nano、MOSS-Image 等模型的文本与图像生成。关键机制包括：投机解码（DFlash2/MTP/DSpark）、双芯片任务拆分（attention/KV cache 与专家分布在不同芯片）、paged attention 与连续批处理、前缀缓存、PFlash 长提示压缩、KVFlash 系统内存分页。需要 Linux 与 ROCm 7.2+，从源码构建，亦提供 Docker 镜像。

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

- 双芯片协同：R9700 跑 attention/KV cache/热门专家，iGPU 承载其余专家
- 每个模型支持投机解码（DFlash2、MTP、DSpark）
- 提供 OpenAI Chat Completions/Responses 与 Anthropic Messages API，编码 agent 可直连
- PFlash 长提示压缩与 KVFlash 系统内存 KV 分页

## 适用场景

- 在 AMD 消费级 GPU 或 Ryzen AI MAX+ 主机上本地运行大模型
- 为 Claude Code、Codex 等编码 agent 提供本地 API 后端
- 单机多用户并发推理（paged attention + 连续批处理）
- 在双芯片机器上运行超出单卡显存的 MoE 模型

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L33: - OpenAI Chat Completions and Responses, and the Anthropic Messages API
> L85: You need Linux with ROCm 7.2 or newer. Only have one of the two chips? See one chip or another card.

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3019 --> 3080
    line [3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3059, 3061, 3062, 3064, 3066, 3070, 3073, 3074, 3075]
```

2026-11-23 3,024 → 2026-12-22 3,075（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `939392397317` · [字段定义](../../DATASET.md)*
