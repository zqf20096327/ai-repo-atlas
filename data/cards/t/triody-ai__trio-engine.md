# triody-ai/trio-engine

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/triody-ai/trio-engine) · [官网](https://triody-ai.github.io/trio-engine/) · 组织维护

**实时全双工语音/视频模型的推理引擎，面向开发者**

Trio Engine 以单一定时调度器和每 GPU 单一内存池运行 live model 会话的各阶段，服务全双工语音通话、边播边控视频等分钟级长会话负载，暴露 OpenAI 兼容端点（含 Realtime API）。通过 `trio serve` 启动 14 类流水线（personaplex、moshi、qwen3-omni、dit、视频生成等），提供 trio bench 基准、Docker 镜像、Kubernetes 部署文档；CPU 可运行小模型，Apache 2.0 许可，附带 macOS 语音客户端 taco。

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

- 单一 deadline 调度器与每 GPU 共享内存池统一管理所有会话阶段
- 覆盖全双工语音、语音翻译、多模态、图像与视频共 14 类流水线
- 暴露 OpenAI 兼容端点，含 Realtime API 与 /v1/realtime/calls
- 小模型可在笔记本 CPU 上通过 OpenAI API 应答

## 适用场景

- 在单张 GPU 上承载多路全双工语音通话
- 为实时语音/视频模型部署生产级推理服务
- 本地试用 Hugging Face 上的 Omni 类模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Realtime-native inference engine for live models
> L31: stage of every session under one deadline scheduler and
> L65: trio serve nvidia/personaplex-7b-v1

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio-engine 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 25 --> 43
    line [26, 34, 42]
```

2026-12-23 26 → 2026-12-25 42（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `271ab933fb02` · [字段定义](../../DATASET.md)*
