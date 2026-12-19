# jesdga95/basalt

⭐ 8,563 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地大模型推理引擎**

Basalt 是一个在 NVIDIA Blackwell GPU（sm_120/sm_121）上运行的大语言模型本地推理引擎，支持 Linux/Windows x64 与 Arm64（DGX Spark、RTX Spark），混合专家模型放不进显存的专家权重驻留系统内存，并支持多 GPU。服务器提供 OpenAI 与 Anthropic 兼容 API，附带 web UI、文档/图像/视频输入读取与 basalt doctor 环境自检。需 R580+ 驱动、CUDA 13 cuBLAS；可用预编译包或 CMake 从源码构建，MIT 许可。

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

- 面向 Blackwell GPU（sm_120/sm_121）的本地推理，MoE 专家权重溢出到系统内存
- 服务器提供 OpenAI 与 Anthropic 兼容 API，附 /docs、/redoc 与 web UI
- 支持图像/文档（PDF、文本）与视频输入（需 --vision 与 FFmpeg）
- basalt doctor 一行列出缺失的驱动、GPU、cuBLAS、Python 包及修复方式

## 适用场景

- 在本地 Blackwell 显卡上离线运行 35B-A3B 级别的 MoE 大模型
- 给本地开发环境提供 OpenAI 兼容的推理服务端口
- 在同一台机器上用多 GPU 运行放不进单卡显存的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI
> L109: Send the first message with the OpenAI-compatible API:


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2ab01380a213` · [字段定义](../../DATASET.md)*
