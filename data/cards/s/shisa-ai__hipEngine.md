# shisa-ai/hipEngine

⭐ 110 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/shisa-ai/hipEngine) · 组织维护

**面向 AMD Radeon GPU 的 ROCm 本地 LLM 推理引擎**

ROCm 原生的本地推理引擎，由 Python 宿主加自研 HIP 内核构成，不依赖 PyTorch，负责模型加载、生成与 OpenAI 兼容服务。面向持有 AMD Radeon 显卡（gfx1100/gfx1151）的用户，支持 GGUF 等权重格式、连续批处理、前缀缓存、共享 KV 池与 MTP 投机解码。限制：每进程仅支持单 GPU，未实现多卡推理；硬件白名单外的架构不自动兼容。提供 PyPI 安装与源码两种方式。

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

- HIP 内核针对 RDNA3/RDNA3.5 从零编写，无 PyTorch 依赖
- OpenAI 兼容服务器：chat/completions、SSE、tools、结构化输出校验
- 连续批处理、radix 前缀缓存与共享 KV 池
- 支持 MTP 投机解码与 DMS 长上下文（262,144 token）

## 适用场景

- 在 RX 7900 XTX / W7900 / Strix Halo 上本地跑开源大模型
- 给 coding agent 或聊天客户端提供本地 OpenAI 兼容 API
- 多请求并发场景下的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: hipEngine is a ROCm-native local inference engine built primarily for AMD
> L19: - **Drop-in support for existing clients.** The included OpenAI-compatible server
> L236: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "shisa-ai/hipEngine 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 104 --> 111
    line [105, 106, 110]
```

2026-12-27 105 → 2026-12-31 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `71507f7c6d65` · [字段定义](../../DATASET.md)*
