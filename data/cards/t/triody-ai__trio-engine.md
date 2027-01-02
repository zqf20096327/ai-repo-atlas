# triody-ai/trio-engine

⭐ 48 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/triody-ai/trio-engine) · [官网](https://triody-ai.github.io/trio-engine/) · 组织维护

**实时原生推理引擎：在单 GPU 上调度多路实时语音/视频会话**

面向 live 模型（边听边说、边播边导的视频、边看边动的机器人）的推理引擎：把传统多级流水线合并为单一 deadline 调度器与每 GPU 一个共享内存池，以降低延迟并提升并发。通过 trio serve 提供多种 pipeline（全双工语音、同声翻译、语音对话、文生图/视频等），暴露 /v1/realtime、OpenAI 兼容等端点。附 bench 工具、cookbook、Docker 镜像与 Kubernetes 部署文档；以 research preview 形式开源，Apache 2.0。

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

- 单一 deadline 调度器 + 每 GPU 一个内存 arena 的实时调度机制
- 支持 16 种 pipeline：全双工语音、同声翻译、语音/视频生成等，一行 trio serve 启动
- 暴露 /v1/realtime 与 OpenAI 兼容端点，配 trio bench 基准工具
- 提供 Docker 镜像、Kubernetes 部署与在线 playground

## 适用场景

- 在单张 GPU 上承载多路全双工语音通话会话
- 为 live 模型提供带延迟 SLO 的推理服务部署
- 通过 OpenAI 兼容 API 在笔记本 CPU 上跑小型对话模型
- 流式语音翻译与边生成边控制的视频推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Realtime-native inference engine for live models
> L31: stage of every session under one deadline scheduler and
> L65: trio serve nvidia/personaplex-7b-v1

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio-engine 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 24 --> 49
    line [26, 34, 42, 45, 47, 47]
```

2026-12-23 26 → 2027-01-02 47（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0059b6e34532` · [字段定义](../../DATASET.md)*
