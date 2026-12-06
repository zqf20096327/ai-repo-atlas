# Luce-Org/lucebox

⭐ 3,044 · C++ · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向 AMD 消费级硬件的本地 LLM 推理引擎**

开源推理引擎，针对 AMD R9700 显卡与 Ryzen AI MAX+ 处理器的单卡或同机双芯部署，将 attention/KV cache 与 MoE 专家分配到两块芯片运行。支持推测解码（DFlash2/MTP/DSpark）、分页注意力与连续批处理、前缀缓存、PFlash 长提示压缩与 KVFlash 系统内存分页。提供 OpenAI 与 Anthropic 兼容 API，通过 GGUF 权重加载 Qwen、DeepSeek 等模型。需 Linux 与 ROCm 7.2+，源码编译安装，另有 Docker 镜像与 CUDA 构建用于 NVIDIA GPU。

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

- 双芯协同：R9700 运行 attention/KV cache，iGPU 承载 MoE 专家
- 推测解码覆盖所有模型（DFlash2、MTP、DSpark）
- 兼容 OpenAI Chat Completions、Responses 与 Anthropic Messages API
- PFlash 长提示压缩与 KVFlash 跨系统内存分页

## 适用场景

- 在没有数据中心 GPU 的本地硬件上运行大模型推理
- 为编程 Agent 提供本地 OpenAI/Anthropic 兼容 API 后端
- 单机多用户场景下的并发推理服务
- 长上下文文档问答（最高 256K tokens）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L33: - OpenAI Chat Completions and Responses, and the Anthropic Messages API
> L79: You need Linux with ROCm 7.2 or newer. Only have one of the two chips? See one chip or another card.

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2999 --> 3048
    line [3003, 3004, 3007, 3011, 3015, 3016, 3018, 3023, 3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044]
```

2026-11-12 3,003 → 2026-12-06 3,044（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b64250c5b26d` · [字段定义](../../DATASET.md)*
