# syntheticminds-lab/Astral-Inference-Server

⭐ 4 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/syntheticminds-lab/Astral-Inference-Server) · [官网](https://www.syntheticmindslab.com/astral) · 组织维护

**面向开发者的 NVIDIA GPU 上 LLM 推理服务器，OpenAI 兼容**

由 Synthetic Minds LTD 开发的 LLM 推理引擎与 OpenAI 兼容服务器：宿主侧用 Rust，所有算子为手写 CUDA 内核，单二进制发行且无 Python 运行时。技术机制包括逐层验证的 CUDA 内核、CUDA graphs 与程序化依赖启动、端到端低精度权重、投机解码（自适应 draft 长度）、continuous batching，可直接加载 safetensors 与 GGUF 检查点。当前支持 Inkling 2 Mini 与 Qwen3.8-27B；运行需 Linux、NVIDIA GPU 与 CUDA 12.8+。提供免费的 Developer 版（Apache-2.0）与商业 Enterprise 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust + CUDA 单二进制推理服务器，无 Python 运行时
- OpenAI 兼容 API：/v1/completions、/v1/chat/completions、流式、工具调用
- 投机解码与自适应 draft 长度，continuous batching（批内输出与单独请求 bit 级一致）
- 直接加载原生 safetensors 与 GGUF 文件

## 适用场景

- 在 NVIDIA GPU 上部署 LLM 推理服务
- 以 OpenAI 兼容 API 接入现有应用与 agent 流程
- 运行支持投机解码与 int8 tensor-core 的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Astral Inference Server is an inference engine and OpenAI-compatible server for large language models. The host sid
> L41: - An OpenAI-compatible API server: `/v1/completions`, `/v1/chat/completions`, streaming, stop strings, reasoning ou
> L49: - Inkling 2 Mini, with or without its DSpark draft

## 星数曲线

```mermaid
xychart-beta
    title "syntheticminds-lab/Astral-Inference-Server 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-29 3 → 2026-12-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aae9f8f19f8a` · [字段定义](../../DATASET.md)*
