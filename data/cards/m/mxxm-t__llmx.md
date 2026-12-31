# mxxm-t/llmx

⭐ 23 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mxxm-t/llmx) · 个人维护

**零依赖 C++ LLM 推理运行时：本地跑 GGUF 并提供 OpenAI 兼容服务**

从零编写的单程序 C++ LLM 推理运行时：读取 GGUF 与 Qwen 系列量化/非量化 safetensors，从 Hugging Face 下载模型，支持 CPU（AVX2/FMA/F16C）与 Vulkan、ROCm GPU（CUDA 在开发中），可在多 GPU 间做层分割或张量分割，并提供多用户 OpenAI 兼容 API 服务器（带 key 鉴权、无 TLS）与浏览器聊天伴侣、健康面板。附带投机草稿（lookup/embedded/模型自带 drafter）与会话缓存（RAM/磁盘）。面向在自己机器上运行 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制：pull 下载、终端聊天、generate 补全与 serve 服务
- OpenAI 兼容端点（/v1/chat/completions 等）支持流式与工具调用
- 多 GPU 层分割/张量分割与 MoE 专家卸载到系统内存
- 多种投机解码 drafter 与跨重启的磁盘会话缓存

## 适用场景

- 在自己机器的 CPU 或 AMD/NVIDIA GPU 上本地运行 GGUF 模型
- 为编辑器或 agent 提供本地 OpenAI 兼容推理端点
- 单卡装不下的大模型按层/张量切分到多 GPU 或加内存运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: llmx runs large language models on your own machine: on the CPU, on AMD and NVIDIA GPUs through Vulkan, and on AMD G
> L8: It reads GGUF files and dense Qwen3 and Qwen 3.5 safetensors directories, plain or quantized by AWQ, GPTQ, compresse
> L106: - The server speaks the OpenAI API (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), streamed or whole, w

## 星数曲线

```mermaid
xychart-beta
    title "mxxm-t/llmx 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 3 --> 24
    line [4, 10, 13, 14, 15, 17, 19, 18, 20, 21, 22, 23, 23]
```

2026-11-06 4 → 2026-12-31 23（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `aab46e3f956d` · [字段定义](../../DATASET.md)*
