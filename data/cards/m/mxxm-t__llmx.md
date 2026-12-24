# mxxm-t/llmx

⭐ 21 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mxxm-t/llmx) · 个人维护

**本地运行 LLM 的零依赖 C++ 推理运行时与 OpenAI 兼容服务器**

从零编写、无第三方依赖的 C++ LLM 推理运行时：单程序即可在 CPU（需 AVX2/FMA/F16C）、AMD/NVIDIA GPU（Vulkan）与 AMD GPU（ROCm）上运行 GGUF 与 safetensors 模型，支持 AWQ/GPTQ/FP8 量化，从 Hugging Face 拉取模型，提供终端聊天与 OpenAI 兼容 API（/v1/chat/completions 等，含工具调用与 key 鉴权）。支持单模型跨多 GPU 的层分割与张量分组、MoE 专家内存卸载、speculative drafting 加速与对话缓存。提供 releases 二进制包、Docker 镜像与源码编译（CMake + C++17）；CUDA 后端尚在开发中。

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

- 无第三方依赖的单程序：pull/聊天/推理/API 服务一体
- CPU、Vulkan（AMD/NVIDIA）与 ROCm（AMD）多后端，CUDA 开发中
- 层分割与张量分组实现单模型跨多 GPU，MoE 专家可驻留系统内存
- OpenAI 兼容多用户服务器，附浏览器聊天界面与健康面板

## 适用场景

- 在本地或自有服务器上离线运行 GGUF/safetensors 大模型
- 给编辑器和 agent 提供本地 OpenAI 兼容 API 端点
- 单卡显存放不下的模型按层拆到多卡加内存运行
- 测量自有机器的推理速度（llmx bench）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: llmx runs large language models on your own machine: on the CPU, on AMD and NVIDIA GPUs through Vulkan, and on AMD G
> L106: - The server speaks the OpenAI API (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), streamed or whole, w
> L91: - **Docker:** `ghcr.io/mxxm-t/llmx:X.Y.Z-vulkan`, `X.Y.Z-rocm7` and `X.Y.Z-rocm10` run `llmx`, and `X.Y.Z-chat` the

## 星数曲线

```mermaid
xychart-beta
    title "mxxm-t/llmx 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 22
    line [4, 10, 13, 14, 15, 17, 19, 18, 20, 21, 21]
```

2026-10-27 4 → 2026-12-24 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bac9a069851e` · [字段定义](../../DATASET.md)*
