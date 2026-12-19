# video-db/videodb-capture-quickstart

⭐ 29 · Python · ISC · 推送 2026-12-03 · [GitHub](https://github.com/video-db/videodb-capture-quickstart) · [官网](https://docs.videodb.io/pages/ingest/capture-sdks/overview) · 组织维护

**让 AI agent 实时读取桌面屏幕与声音的开发者 SDK**

VideoDB Capture SDK 提供实时桌面采集能力：后端创建会话并签发短时令牌，桌面客户端据此流式传输屏幕、麦克风与系统音频，云端执行转录、视觉描述、语义索引等 AI 处理，通过 webhook 与 WebSocket 返回结构化事件（2 秒内）。提供 Node.js 与 Python 双 SDK、6 个可本地运行的示例应用（会议助手、生产力追踪、agent 技能录制等）。使用需注册获取 API key，处理在 VideoDB Cloud 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 采集屏幕、麦克风、系统音频三路通道并返回带时间戳的结构化事件
- 后端持有 API key、客户端仅用短时会话令牌的令牌分发机制
- Node.js 与 Python 双语言 SDK，附 6 个可本地运行的完整示例应用
- 录制桌面工作流并可编译为可复用的 AI-agent 技能（Open Record & Replay）

## 适用场景

- 给我的编码 agent 加上屏幕感知和语音感知能力
- 做实时会议转录和会议纪要工具
- 做屏幕录制后用自然语言查询内容的应用

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L34: The Capture SDK below is for writing code against VideoDB yourself.
> L40: A real-time desktop capture SDK that lets your AI see and hear what's happening on a user's screen.
> L42: VideoDB Capture gives AI agents eyes and ears—stream screen, mic, and system audio for real-time processing, delive

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-capture-quickstart 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-20 29 → 2026-12-19 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `37898d7a453a` · [字段定义](../../DATASET.md)*
