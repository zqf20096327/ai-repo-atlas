# triody-ai/trio-engine

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/triody-ai/trio-engine) · [官网](https://triody-ai.github.io/trio-engine/) · 组织维护

**实时推理引擎：为全双工语音/视频 live 模型提供低延迟服务**

面向 live 模型（全双工语音、边播边控视频等）的实时推理引擎：将各会话的编码器/解码器/vocoder 等阶段置于同一 deadline 调度器与每 GPU 共享内存池下，提供 `trio serve` 服务器与 `/v1/realtime`、`/v1/chat/completions` 等 API 端点，覆盖十余种 pipeline（Moshi、Qwen3-Omni、DiT、MiniMax-H3 等），并以 goodcall（Poisson 到达 + 帧延迟 SLO）给出并发/延迟基准。面向需在 GPU 上托管实时会话模型的开发者；PersonaPlex 权重需在 Hugging Face 接受许可，语音示例需 Linux + NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 deadline 调度器 + 每 GPU 共享内存池的统一会话调度
- `trio serve` 提供 OpenAI 兼容端点（/v1/realtime、/v1/chat/completions 等）
- 支持 14 种 pipeline：全双工语音、同声翻译、流式视频生成等
- 提供 `trio bench` 基准与 Docker/Kubernetes 部署文档

## 适用场景

- 在单卡 GPU 上托管全双工语音通话模型并控制延迟
- 通过 OpenAI 兼容 API 服务多模态实时模型
- 评估不同服务器在延迟预算下的并发容量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **trio is the first realtime-native inference engine for live models:**
> L31: stage of every session under one deadline scheduler and
> L97: |`personaplex`|Full-duplex speech: a call, both sides at once|`nvidia/personaplex-7b-v1`|`/v1/realtime`, `/v1/realt

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio-engine 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 24 --> 49
    line [26, 34, 42, 45, 47, 47]
```

2026-12-23 26 → 2027-01-01 47（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `453453863767` · [字段定义](../../DATASET.md)*
