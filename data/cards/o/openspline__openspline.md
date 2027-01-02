# openspline/openspline

⭐ 524 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/openspline/openspline) · [官网](https://www.openspline.dev/) · 组织维护

**给语音 AI Agent 加实时数字人面孔：5 行代码生成同步口型视频**

将人像照片与语音 Agent 生成的音频流合成为口型同步的实时视频，支持云端托管与自有 NVIDIA GPU 自托管两种运行方式。提供 Python 与 Node SDK、内置查看器与 React/Web 组件展示。通过连接器接入既有 Agent：OpenAI Realtime、LiveKit、Gemini Live、ElevenLabs Agents、Pipecat 等，保留原有提示词、工具与语音服务商；也支持任意异步 PCM16 音频迭代器的自定义连接器。限制：仅支持 NVIDIA GPU（CUDA 12.6/12.8），AMD 与 Apple GPU 尚不支持，每个 worker 一次服务一个会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人像+音频流生成口型同步实时视频，Python 5 行代码接入
- 提供 OpenAI Realtime/LiveKit/Gemini/ElevenLabs/Pipecat 等连接器
- 云端托管与自托管双模式，多 GPU worker 可配置
- 内置 demo 查看器、React 组件与 web 组件展示

## 适用场景

- 为已有语音 Agent 添加实时数字人形象
- 在直播或客服场景展示带口型同步的 AI 头像
- 自托管 GPU 上私有化运行头像生成服务

## 场景标签

`语音 Agent` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L8: **Add a live face to any voice AI agent in five lines.** Turn a portrait and generated audio into synchronized video
> L14: - **Bring your agent.** Keep your prompts, tools, microphone, and voice provider.
> L46: **GPU compatibility:** PyTorch uses CUDA 12.8 for Blackwell (including RTX 50-series) and CUDA 12.6 for older NVIDI

## 星数曲线

```mermaid
xychart-beta
    title "openspline/openspline 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 449 --> 526
    line [455, 463, 465, 468, 470, 473, 474, 475, 477, 478, 486, 491, 493, 494, 495, 500, 501, 502, 503, 504, 506, 511, 517, 520, 520]
```

2026-12-04 455 → 2027-01-02 520（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fe7fa1cc6149` · [字段定义](../../DATASET.md)*
