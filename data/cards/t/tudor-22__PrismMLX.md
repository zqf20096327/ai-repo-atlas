# tudor-22/PrismMLX

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tudor-22/PrismMLX) · 个人维护 · 中文 README

**面向 Apple silicon 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

PrismMLX 是运行于 MLX 的本地文本模型推理引擎，组合普通目标解码、工作量感知查找投机、可选 DFlash 投机与精确目标验证；从 Hugging Face 加载版本化模型包，支持 4-bit/8-bit 量化模型，并提供 OpenAI 兼容的 chat/completion/model-list API。`prism-mlx serve` 同时启动一个仅绑定本机的内置 WebUI。当前要求 macOS + Apple silicon + Python 3.12；服务器单 worker 单并发序列，模型支持依赖已安装的 mlx-vlm 适配器与检查点张量布局。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精确目标验证的投机解码：查找投机 + DFlash + Qwen MTP 头
- OpenAI 兼容 chat/completion/model-list 端点及流式响应
- 内置本地 WebUI，含 Thinking 开关与逐响应 tokens/s 统计
- 多轮对话缓存后缀 prefill 复用，报告 cached_tokens

## 适用场景

- 在 MacBook 等 Apple 设备上本地运行量化 LLM
- 为本地工具提供 OpenAI 兼容推理端点
- 通过本地 WebUI 直接与模型对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L52: PrismMLX is an MLX inference engine for supported local text models. It combines
> L55: chat and completion server with a focused `prism-mlx serve` command.
> L207: The current server runs one worker and one sequence at a time:

## 星数曲线

```mermaid
xychart-beta
    title "tudor-22/PrismMLX 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 7 --> 13
    line [8, 9, 10, 11, 12, 12]
```

2026-12-16 8 → 2026-12-26 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5445cab763a3` · [字段定义](../../DATASET.md)*
