# dynalm-project/dynalm

⭐ 28 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dynalm-project/dynalm) · [官网](https://dynalm.in) · 组织维护

**在本地 CPU/GPU 运行 LLM 的开源推理引擎，提供 OpenAI 兼容 API**

DynaLM 是一个无需 Python/PyTorch/Docker 的单程序本地 LLM 推理引擎，支持 macOS/Linux/Windows，通过 curl/PowerShell 脚本安装，也可用 Docker 运行。内置 OpenAI 兼容 API（chat/completions、embeddings、rerank、音频转录与合成），支持 GGUF 等格式与 Llama、Qwen、Gemma、Phi、Mistral、DeepSeek 等模型家族，提供连续批处理、分页 KV 缓存与前缀共享以服务多用户。GPU 侧 Apple Metal 已验证，Vulkan/CUDA 为实验性；README 包含与 llama.cpp、Ollama 的自测性能对比数据，但注明仅自有客户端通过 API 验证。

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

- OpenAI 兼容 API 服务器，含 embeddings、rerank、语音转录/合成端点
- 连续批处理、分页 KV 缓存与前缀共享的多用户机制
- 支持 GGUF、SafeTensors、GPTQ、AWQ 格式与多种量化（Q2_K 到 F32）
- Apple Metal GPU 支持已验证，Vulkan/CUDA 为实验性

## 适用场景

- 在个人电脑上离线运行聊天模型并保证提示词不出本机
- 为基于 OpenAI SDK/LangChain 的工具提供本地 API 后端
- 多用户并发场景下的本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: **DynaLM is a free program that runs AI chat models on your own computer.** It works on your
> L37: - **Works with your tools.** It has a built-in OpenAI-compatible API (`/v1/chat/completions`,
> L41: - **Built for many users.** Continuous batching, a paged KV cache and prefix sharing keep

## 星数曲线

```mermaid
xychart-beta
    title "dynalm-project/dynalm 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-11", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 30
    line [3, 4, 13, 15, 18, 20, 21, 22, 23, 24, 26, 27, 28, 28]
```

2026-10-31 3 → 2027-01-02 28（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cb10819a2e2d` · [字段定义](../../DATASET.md)*
