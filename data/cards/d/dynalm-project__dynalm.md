# dynalm-project/dynalm

⭐ 28 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dynalm-project/dynalm) · [官网](https://dynalm.in) · 组织维护

**在 Mac/Linux/Windows 本地运行 LLM 的引擎，内置 OpenAI 兼容服务器**

单二进制本地 LLM 推理引擎：无需 Python/PyTorch/Docker，支持拉取 GGUF 模型、CLI 聊天与 OpenAI 兼容 API 服务（/v1/chat/completions 等），附带浏览器版 DynaLM Studio 查看实时速度与内存。支持 CPU 与 GPU（Apple Metal 已验证，Vulkan/CUDA 实验性）、连续批处理、分页 KV 缓存、前缀共享，以及基于磁盘的 MoE 专家加载。安装用 shell/PowerShell 脚本或 Docker；llama.cpp/Ollama 为其基准对比与命令对照对象。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API 服务器（chat/completions、streaming）
- CPU 与 Apple Metal GPU 运行，Vulkan/CUDA 为实验性支持
- 支持 Llama、Qwen、Gemma、Phi、Mistral、Granite、DeepSeek 等 GGUF 模型族
- 连续批处理、分页 KV 缓存、前缀共享，支持多用户并发

## 适用场景

- 在本地离线运行聊天模型，数据不出机器
- 为基于 OpenAI API 的工具提供本地后端
- 在单机上用 API 服务并发服务多个用户

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: **DynaLM is a free program that runs AI chat models on your own computer.** It works on your
> L37: - **Works with your tools.** It has a built-in OpenAI-compatible API (`/v1/chat/completions`,
> L41: - **Built for many users.** Continuous batching, a paged KV cache and prefix sharing keep

## 星数曲线

```mermaid
xychart-beta
    title "dynalm-project/dynalm 星数(近 13 点)"
    x-axis ["2026-10-30", "2026-11-11", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 30
    line [3, 4, 13, 15, 18, 20, 21, 22, 23, 24, 26, 27, 28]
```

2026-10-30 3 → 2027-01-01 28（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0b455f56e391` · [字段定义](../../DATASET.md)*
