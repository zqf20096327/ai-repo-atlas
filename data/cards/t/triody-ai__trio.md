# triody-ai/trio

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/triody-ai/trio) · [官网](https://triody.io) · 组织维护

**面向实时交互模型的实时原生推理引擎，服务语音/视频会话**

针对 hold 数分钟会话、按帧截止时间输出（语音通话、流式视频、机器人控制）的 live 模型设计的推理引擎：将编码器、解码器、vocoder 等各阶段置于单一 deadline 调度器与每 GPU 一个内存池下统一调度。通过 `trio serve` 提供 OpenAI 兼容端点（含 Realtime API），内置 personaplex、moshi、qwen3-omni 等 13 类 pipeline。需 Python 3.10+，Linux 加 NVIDIA GPU 运行完整功能，CPU 可跑小模型文本端点。以 Apache 2.0 研究预览形式开源。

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

- 单一 deadline 调度器跨会话/跨阶段调度，每 GPU 一个共享内存 arena
- 提供 OpenAI 兼容端点，含 /v1/realtime、/v1/chat/completions、/v1/videos 等
- 支持 13 类 pipeline：全双工语音、边播边导的视频、语音同传、图像生成等
- 附带 trio bench 基准测量与 taco 语音助手示例应用

## 适用场景

- 自托管全双工语音通话模型并对外提供 Realtime API
- 在严格时延预算下部署语音/视频实时推理服务
- 在笔记本 CPU 上通过 OpenAI 兼容接口跑小模型文本对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **trio is the first realtime-native inference engine for live models:**
> L31: stage of every session under one deadline scheduler and
> L80: has the other extras, the Docker image and building from source.

## 星数曲线

```mermaid
xychart-beta
    title "triody-ai/trio 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20"]
    y-axis "stars" 18 --> 25
    line [19, 21, 24, 24]
```

2026-12-10 19 → 2026-12-20 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8909bf0a1e0d` · [字段定义](../../DATASET.md)*
