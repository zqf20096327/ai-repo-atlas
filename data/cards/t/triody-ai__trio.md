# triody-ai/trio

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/triody-ai/trio) · [官网](https://triody.io) · 组织维护

**实时推理引擎：为语音/视频实时会话模型提供低延迟服务**

面向 live model（全双工语音、边播边控视频、实时机器人）的推理引擎，将传统分阶段流水线合并为单一 deadline 调度器与每 GPU 一个内存池。通过 `trio serve` 以 OpenAI Realtime/Chat 兼容端点服务多种模型管线（personaplex、moshi、qwen-omni、llm 等 13 种），提供 `trio bench` 基准工具、Docker 镜像、Kubernetes 部署文档与 playground 前端。无 GPU 时可经 OpenAI 兼容 API 在笔记本 CPU 运行小模型。Apache 2.0 许可，2026-12 以 research preview 开源。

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

- 单一 deadline 调度器与每 GPU 内存池的实时调度机制
- 13 条可 `trio serve` 的模型管线，暴露 /v1/realtime、/v1/chat/completions 等 OpenAI 兼容端点
- 提供 trio bench 测量与 Kubernetes/TURN 中继的生产部署文档
- 无 GPU 时可在笔记本 CPU 上以 OpenAI 兼容 API 运行小模型

## 适用场景

- 自托管全双工语音通话模型并通过 Realtime API 接入应用
- 部署带摄像头输入的实时多模态会话服务
- 在延迟预算约束下评估单 GPU 可承载的并发会话数
- 在 CPU 笔记本上经 OpenAI 兼容接口运行小模型

## 场景标签

`推理引擎` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Realtime-native inference engine for live models
> L31: stage of every session under one deadline scheduler and
> L63: pip install 'trio-engine[duplex]'

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 18 --> 25
    line [19, 21, 24, 24]
```

2026-12-10 19 → 2026-12-19 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f31e0e6961ba` · [字段定义](../../DATASET.md)*
