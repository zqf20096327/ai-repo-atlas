# shisa-ai/hipEngine

⭐ 105 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/shisa-ai/hipEngine) · 组织维护

**面向 AMD Radeon GPU 的 ROCm 原生本地 LLM 推理引擎**

为 AMD Radeon GPU 构建的本地推理引擎，用自研 HIP 内核实现免 PyTorch 的模型加载与生成，提供 OpenAI 兼容 API 服务与内置终端 chat。面向持有 RX 7900 XTX / W7900（gfx1100）与 Strix Halo（gfx1151）硬件的用户。支持 GGUF 等多种权重格式、连续批处理、前缀缓存、共享 KV 池与 MTP 投机解码。限制：每进程仅支持单 GPU，不支持多卡；Linux x86-64 且需 ROCm 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HIP 内核从零编写，针对 RDNA 3/3.5 调优，无 PyTorch 依赖
- OpenAI 兼容服务端，支持 completion/chat、SSE、logprobs、tools、结构化输出校验
- 连续批处理、radix 前缀缓存与共享 KV 池，面向多并发请求
- 支持语言、OCR、预测、ASR/TTS、音乐生成等多类模型

## 适用场景

- 在 Strix Halo 或 RX 7900 XTX 上本地部署 LLM 并以 OpenAI 兼容 API 提供服务
- 为本地 agent 与多并发请求场景做推理服务
- 在 24 GB 显卡上通过 DMS 扩展长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: hipEngine is a ROCm-native local inference engine built primarily for AMD
> L19: - **Drop-in support for existing clients.** The included OpenAI-compatible server
> L236: |AMD|Linux x86-64, Python 3.11+ and ROCm with `hipcc` and `libamdhip64.so`|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32c936f2064a` · [字段定义](../../DATASET.md)*
