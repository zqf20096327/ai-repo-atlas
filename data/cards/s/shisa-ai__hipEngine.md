# shisa-ai/hipEngine

⭐ 110 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/shisa-ai/hipEngine) · 组织维护

**面向 AMD Radeon GPU 的 ROCm 本地 LLM 推理引擎**

hipEngine 是一个 ROCm-native 的本地推理引擎，由小型 Python 宿主与从零编写的 HIP 内核组成，不依赖 PyTorch，支持模型加载、文本生成与 OpenAI 兼容的 HTTP 服务。主要针对 RDNA3（RX 7900 XTX / W7900）与 Strix Halo（gfx1151）硬件调优，支持连续批处理、前缀缓存、共享 KV 池与投机解码（MTP），并提供内置 chat 接口。限制包括：单卡单模型、模型不可跨卡切分，ROCm 7.x 以上环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容服务器，支持 completion/chat/SSE/tools/结构化输出校验
- 连续批处理、radix 前缀缓存与共享 KV 池，面向多并发请求
- 无 PyTorch 运行时依赖，内核在首次加载时编译缓存
- 支持 GGUF/safetensors 等多种权重格式与语言、OCR、ASR/TTS、预测等多类模型

## 适用场景

- 在 Strix Halo 或 RX 7900 XTX 上本地运行大语言模型
- 为本地 agent 应用提供 OpenAI 兼容的推理服务端
- 多用户并发请求下的本地推理服务部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: hipEngine is a ROCm-native local inference engine built primarily for AMD
> L19: - **Drop-in support for existing clients.** The included OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "shisa-ai/hipEngine 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 104 --> 111
    line [105, 106, 110, 110]
```

2026-12-27 105 → 2027-01-02 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1877224a5e68` · [字段定义](../../DATASET.md)*
