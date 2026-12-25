# dynalm-project/dynalm

⭐ 21 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dynalm-project/dynalm) · [官网](https://dynalm.in) · 组织维护

**本地 LLM 推理引擎：CPU/GPU 跑 GGUF 模型并提供 OpenAI 兼容 API**

单一可执行程序，无需 Python/PyTorch/Docker，下载后可完全离线运行，提示词不出本机且无遥测。内置 pull/run/serve 命令、OpenAI 兼容 API（chat/completions/models、流式）与浏览器端 DynaLM Studio；通过连续批处理、分页 KV 缓存与前缀共享支撑多用户并发。支持 Metal/Vulkan/CUDA 后端及 GGUF 等多种格式，MoE 大模型可 --experts-from-disk 部分驻留磁盘。README 附带与 llama.cpp/Ollama 的自测对比数据。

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

- OpenAI 兼容 API 服务器（/v1/chat/completions、/v1/completions、/v1/models、流式）与 DynaLM Studio 实时监控页面
- 连续批处理、分页 KV 缓存与 prefix sharing 支撑多用户并发
- 支持 Metal、Vulkan（实验）、CUDA（实验）与 AVX2/AVX-512/AMX CPU 路径
- 支持 GGUF/SafeTensors/GPTQ/AWQ，MoE 模型可用 --experts-from-disk 降低内存占用

## 适用场景

- 在 Mac/Windows/Linux 本机离线运行 Llama、Qwen、Gemma 等模型聊天
- 本地起一个 OpenAI 兼容 API，让现有工具接入本地模型
- 小内存设备通过磁盘换内存方式运行超 RAM 的 MoE 模型
- 多用户共享一台机器的推理服务（连续批处理）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: **DynaLM is a free program that runs AI chat models on your own computer.** It works on your
> L37: - **Works with your tools.** It has a built-in OpenAI-compatible API (`/v1/chat/completions`,
> L41: - **Built for many users.** Continuous batching, a paged KV cache and prefix sharing keep

## 星数曲线

```mermaid
xychart-beta
    title "dynalm-project/dynalm 星数(近 8 点)"
    x-axis ["2026-10-23", "2026-11-11", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 22
    line [3, 4, 13, 15, 18, 20, 21, 21]
```

2026-10-23 3 → 2026-12-25 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6703b318c0f3` · [字段定义](../../DATASET.md)*
