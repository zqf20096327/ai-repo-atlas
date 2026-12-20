# mxxm-t/llmx

⭐ 21 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mxxm-t/llmx) · 个人维护

**在本机 CPU/GPU 上运行 LLM 并提供 OpenAI 兼容 API 的 C++ 推理运行时**

零依赖、从零编写的 C++ LLM 推理程序：在 CPU（要求 x86-64 AVX2/FMA/F16C）以及通过 Vulkan、ROCm 的 AMD/NVIDIA GPU 上运行 GGUF 与部分 safetensors 模型，支持从 Hugging Face 拉取权重、终端对话、层切分/张量并行跨多 GPU、MoE 专家卸载与 drafter 加速。单文件发布，附带 OpenAI 兼容的多用户服务器（API key 文件鉴权、无 TLS）与浏览器聊天界面。CUDA 后端处于开发中，ROCm Windows 为实验性。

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

- 单程序覆盖拉取模型、终端聊天与 OpenAI 兼容 API 服务
- 层切分与张量并行把一个模型分到多块 GPU，MoE 专家可留在系统内存
- CPU 需 x86-64 AVX2/FMA/F16C，支持 Vulkan、ROCm 后端，CUDA 开发中
- 服务器支持会话缓存、磁盘持久化、tool calls 与 --drafter 投机解码

## 适用场景

- 在没有云服务时在自己的机器上运行本地 LLM
- 给支持 OpenAI 端点的编辑器或 agent 提供本地推理后端
- 模型超出单卡显存时跨多 GPU 或 GPU+内存拆分运行
- 用 llmx bench 测量自己机器上的推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: llmx runs large language models on your own machine: on the CPU, on AMD and NVIDIA GPUs through Vulkan, and on AMD G
> L106: - The server speaks the OpenAI API (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), streamed or whole, w

## 星数曲线

```mermaid
xychart-beta
    title "mxxm-t/llmx 星数(近 11 点)"
    x-axis ["2026-10-23", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 3 --> 22
    line [4, 10, 13, 14, 15, 17, 19, 18, 20, 21, 21]
```

2026-10-23 4 → 2026-12-20 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3334cc75627f` · [字段定义](../../DATASET.md)*
