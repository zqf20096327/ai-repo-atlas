# mxxm-t/llmx

⭐ 21 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mxxm-t/llmx) · 个人维护

**在本地机器运行 LLM 的 C++ 推理运行时，多 GPU 与 OpenAI 兼容服务**

单个程序的 LLM 推理运行时：读取 GGUF 与 safetensors 模型，支持 CPU、Vulkan、ROCm 及开发中的 CUDA 后端，可将一个模型按层或张量切分到多块 GPU，并提供 OpenAI 兼容的多用户 API 服务器与终端聊天。通过 `llmx pull` 从 Hugging Face 下载模型（依赖 curl 8.4+），支持推测解码、多级对话缓存与上下文溢出策略；另附浏览器版聊天伴侣与健康面板（需 Python 3）。无 TLS，需反代暴露网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU / Vulkan / ROCm 多后端，CUDA 开发中
- 层与张量切分将大模型分布到多 GPU，支持 --cpu-moe 混合卸载
- OpenAI 兼容服务器（/v1/chat/completions 等），支持工具调用与流式输出
- 推测解码（lookup/MTP/DSpark 等 drafter）与三级对话缓存

## 适用场景

- 在自己机器或 AMD/NVIDIA GPU 上本地运行 GGUF/safetensors 模型
- 给编辑器和 agent 提供 OpenAI 兼容的本地推理端点
- 单卡显存不足时把模型切分到多块 GPU 或部分放进内存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: llmx runs large language models on your own machine: on the CPU, on AMD and NVIDIA GPUs through Vulkan, and on AMD G
> L6: It reads GGUF files and dense Qwen3 and Qwen 3.5 safetensors directories, plain or quantized by AWQ, GPTQ, compresse
> L22: ./llmx serve "$model" --no-auth                  # an API at http://127.0.0.1:8080/v1

## 星数曲线

```mermaid
xychart-beta
    title "mxxm-t/llmx 星数(近 12 点)"
    x-axis ["2026-10-22", "2026-10-23", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 22
    line [3, 4, 10, 13, 14, 15, 17, 19, 18, 20, 21, 21]
```

2026-10-22 3 → 2026-12-19 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `807e4ba9a4d1` · [字段定义](../../DATASET.md)*
