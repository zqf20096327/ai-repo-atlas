# pegainfer-project/kern-omni

⭐ 57 · Rust · 推送 2026-11-24 · [GitHub](https://github.com/pegainfer-project/kern-omni) · 组织维护

**面向语音/图像场景的 Rust 推理服务，提供 OpenAI 兼容接口**

pegainfer 项目下的 pega-omni，以 Rust 实现 OpenAI 兼容的语音与图像推理服务：单进程单引擎循环，音频按引用传递给 HTTP 层，无阶段间 IPC。支持 /v1/audio/speech 流式 TTS、GPT-Live WebSocket 全双工会话与 /v1/images/generations 文生图。内置 CPU 模拟引擎用于前端压测，GPU 引擎需 CUDA toolkit 构建，逐 feature 编译启用 Qwen3-TTS、Higgs TTS 3、PersonaPlex-7B、HiDream-O1-Image 四个引擎。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API：audio/speech、images/generations 及 GPT-Live WebSocket 会话
- 全双工引擎以每 tick 一张 CUDA 图调度所有会话，固定时钟驱动
- 支持参考音频请求（ref_audio/ref_text/x_vector_only_mode）与声音克隆
- Prometheus /metrics 暴露 TTFP、端到端延迟与引擎队列指标

## 适用场景

- 用 OpenAI 客户端不经修改接入自托管 TTS 服务
- 部署低延迟全双工语音会话服务
- 对推理服务前端做负载与播放卡顿压测

## 场景标签

`推理引擎` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  OpenAI-compatible speech and image serving in Rust, from the pegainfer project.
> L22: The repository holds the serving front end, the engine contracts, CPU-only
> L95: |`POST /v1/audio/speech`|OpenAI's request: `model`, `input`, `voice` (name or `{"id": ...}`), `instructions`, `resp

## 星数曲线

```mermaid
xychart-beta
    title "pegainfer-project/kern-omni 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 57, 57]
```

2026-11-26 54 → 2026-12-25 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d3fae9b4c057` · [字段定义](../../DATASET.md)*
