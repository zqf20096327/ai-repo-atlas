# marzukia/qMLX

⭐ 36 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/marzukia/qMLX) · [官网](https://qmlx.mrzk.io) · 个人维护

**面向 Apple Silicon 的 Qwen 混合 MoE 模型推理引擎**

从 Rapid-MLX fork 而来的 Qwen 专用推理引擎，针对 Qwen3.5-122B-A10B 这类 DeltaNet+全注意力混合架构在 Apple Silicon 上的长上下文服务：将注意力 KV 检查点写入 SSD 并在下一轮流式恢复（默认 100 GiB 容量、高低水位淘汰），并提供阶段拆分指标、分歧定位日志与 OpenAI/Anthropic 兼容 API。状态为 Alpha，官方仅支持 M3 Ultra（96GB+ 统一内存）单机单用户（--max-num-seqs 1），仅适配一款模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 混合架构的磁盘 KV 检查点与恢复（int4 存储还原时反量化）
- Drop-in OpenAI / Anthropic API 服务接口
- qmlx doctor 环境自检与离线本地模型目录注册
- 阶段拆分指标与 prefix-cache 分歧的逐 token 定位日志

## 适用场景

- 在 Mac Studio 上以亚秒级恢复替代多分钟冷 prefill 的多轮长对话服务
- agentic 编码流量下的长上下文本地推理
- 无 HuggingFace 网络访问的离线模型服务环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  A Qwen-specialised fork of qMLX for long-context serving of hybrid MoE models on Apple Silicon.
> L20: So the only thing that keeps the model warm is disk KV restore: checkpoint the attention KV to SSD, page it back on
> L145: Drop-in OpenAI / Anthropic API, same as upstream. `--text-only` is required: the vision path is incompatible with 

## 星数曲线

```mermaid
xychart-beta
    title "marzukia/qMLX 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-12 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c95fae5abf04` · [字段定义](../../DATASET.md)*
