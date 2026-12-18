# turbo-tan/tqllm

⭐ 217 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**自建 GPU 上运行大模型的开源 C++ 推理引擎与服务器**

单一 C++ 程序，为 NVIDIA（CUDA）、Apple Silicon（Metal）及旧 AMD 卡（Vulkan）提供本地大模型推理：内置 OpenAI 兼容 API 服务器、聊天页面与监控页。特性包括 TurboQuant 等权重量化、MoE 专家溢出到系统内存、多 GPU 层拆分、DFlash2/MTP 投机解码及精确模式、图像输入与 embeddings。提供 macOS 安装脚本/brew、Linux pip、Docker 与源码构建；V100 与 AMD 后端需源码编译。由个人开发者维护，Apache-2.0 许可并附署名要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器，支持多用户（--np）与多机聚合地址（--peer）
- MoE 专家可溢出到系统 RAM，小卡运行大模型
- DFlash2 与 MTP 投机解码，可开精确模式（--exact on）
- 内置聊天页、监控页、图像输入与 embeddings

## 适用场景

- 在自己的 NVIDIA/Apple Silicon GPU 上本地运行 Qwen、DeepSeek 等开源模型
- 为本地应用提供 OpenAI 兼容的推理 API 端点
- 用较小显存的消费级显卡运行大参数 MoE 模型
- 为编码 agent 配置本地模型后端（tqllm claude/codex/opencode）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run big open models fast on your own GPU.** One C++ program for NVIDIA (CUDA) and Apple Silicon (Metal): an
> L56: - **Serving:** OpenAI-compatible API, many users at once (`--np`), two GPUs, and one address in front of several ma


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `37ab3816a97d` · [字段定义](../../DATASET.md)*
