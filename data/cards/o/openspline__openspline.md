# openspline/openspline

⭐ 520 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/openspline/openspline) · [官网](https://www.openspline.dev/) · 组织维护

**为语音 AI agent 生成实时对口型头像视频的 SDK**

将一张肖像照与 agent 生成的音频流转换为口型同步的实时视频，以 Python/Node SDK 提供，支持 Cloud 托管与自托管 GPU 两种运行方式。内置 OpenAI Realtime、Gemini Live、ElevenLabs、LiveKit 等连接器，也支持任意异步 PCM 音频迭代器的自定义连接器；提供内置 viewer、React 组件与 web component 展示。自托管需 NVIDIA GPU（Linux/WSL2），AMD 与 Apple GPU 尚不支持。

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

- 5 行代码将肖像照+音频流转为实时同步头像视频
- 提供 OpenAI Realtime/Gemini Live/ElevenLabs/LiveKit 连接器与自定义 PCM 连接器
- Python 与 Node 双 SDK，内置 viewer、React 与 web component
- Cloud 托管或自托管 GPU，支持多 worker 与 low/high 质量配置

## 适用场景

- 给自己的语音 agent 加上实时可视化头像
- 在 LiveKit 会话中展示口型同步的数字人视频
- 无 GPU 时通过 Cloud API 生成头像视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: **Add a live face to any voice AI agent in five lines.** Turn a portrait and generated audio into synchronized video
> L46: **GPU compatibility:** PyTorch uses CUDA 12.8 for Blackwell (including RTX 50-series) and CUDA 12.6 for older NVIDI

## 星数曲线

```mermaid
xychart-beta
    title "openspline/openspline 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 445 --> 526
    line [451, 455, 463, 465, 468, 470, 473, 474, 475, 477, 478, 486, 491, 493, 494, 495, 500, 501, 502, 503, 504, 506, 511, 517, 520]
```

2026-12-03 451 → 2027-01-01 520（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fcbd82d37c43` · [字段定义](../../DATASET.md)*
