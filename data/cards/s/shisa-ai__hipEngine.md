# shisa-ai/hipEngine

⭐ 110 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/shisa-ai/hipEngine) · 组织维护

**面向 AMD Radeon GPU 的 ROCm 原生本地 LLM 推理引擎**

hipEngine 是一个 ROCm 原生的本地推理引擎，主要由 Python 宿主程序与自研 HIP 内核组成，不依赖 PyTorch，读取 GGUF 或 safetensors 权重生成文本，并通过 OpenAI 兼容服务器提供补全、chat、SSE 流式、tools、结构化输出校验等接口。面向使用 RX 7900 XTX、Radeon Pro W7900（gfx1100）与 Strix Halo（gfx1151）硬件的本地部署用户。机制上含连续批处理、前缀缓存、共享 KV 池与 MTP 投机解码；限制包括单 GPU 只能加载一个模型、模型不可跨 GPU 切分，首次加载需编译内核耗时较长。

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

- 自研 HIP 内核，无 PyTorch 依赖，针对 RDNA 3/3.5 编写
- OpenAI 兼容服务器支持流式、tools、结构化输出与多模型同端口
- 连续批处理、radix 前缀缓存与共享 KV 池，支持多并发请求
- 除语言模型外还支持 OCR、检索、预测、ASR/TTS 等模型

## 适用场景

- 在没有 NVIDIA 显卡的机器上用 AMD GPU 本地跑 LLM
- 为本地 Agent/编码工具提供 OpenAI 兼容的推理后端
- 在 Strix Halo 小主机上部署 100B 级量化模型
- 本地运行 OCR、语音转写等辅助模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: hipEngine is a ROCm-native local inference engine built primarily for AMD
> L19: - **Drop-in support for existing clients.** The included OpenAI-compatible server
> L242: |AMD|Linux x86-64, Python 3.11+ and ROCm with `hipcc` and `libamdhip64.so`|

## 星数曲线

```mermaid
xychart-beta
    title "shisa-ai/hipEngine 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 104 --> 111
    line [105, 106, 110, 110]
```

2026-12-27 105 → 2027-01-01 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `011a885e6c9f` · [字段定义](../../DATASET.md)*
