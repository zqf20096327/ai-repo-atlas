# triody-ai/trio

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/triody-ai/trio) · [官网](https://triody.io) · 组织维护

**实时语音/视频直播模型的推理引擎，服务开发者**

面向实时（live）模型的推理引擎，将通常拆分多阶段的会话（编码、解码、声码器）纳入同一 deadline 调度器，每 GPU 共享一个内存池，以提升并发、降低延迟。通过 `trio serve` 运行多种 pipeline：全双工语音、实时翻译、视频生成、文本 LLM 等，暴露 OpenAI 风格的 Realtime 与 chat 端点。快速开始要求 Linux 与 NVIDIA GPU（CPU 上可通过小模型运行文本对话），通过 pip 安装，另提供 Docker 镜像与源码构建，文档覆盖部署、生产运维与 Kubernetes。附 taco：Mac 刘海屏语音入口，可走 Trio 或 OpenAI Realtime 并调用本地编码 agent。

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

- 单一 deadline 调度器与每 GPU 内存池统一调度多阶段实时会话
- 支持全双工语音、实时翻译、视频流、文本聊天等多种 pipeline，暴露 OpenAI 风格 Realtime 端点
- 基准声称单 H100 in-process 128 路 PersonaPlex 全双工通话、46ms 中位延迟
- 提供 `trio bench` 基准工具、/metrics 指标、健康检查、Kubernetes 部署文档

## 适用场景

- 部署低延迟全双工语音对话服务
- 运行边生成边可控的实时视频流模型
- 在统一引擎中混合服务语音、视频、文本模型
- 通过 OpenAI 兼容 API 集成实时模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Realtime-native inference engine for live models
> L24: **trio is the first realtime-native inference engine for live models:**
> L31: stage of every session under one deadline scheduler and
> L90: |`personaplex`|Full-duplex speech: a call, both sides at once|`nvidia/personaplex-7b-v1`|`/v1/realtime`, `/v1/realt

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22"]
    y-axis "stars" 18 --> 25
    line [19, 21, 24, 24]
```

2026-12-10 19 → 2026-12-22 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `df513dea6b68` · [字段定义](../../DATASET.md)*
