# royisme/pikabaka

⭐ 45 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/royisme/pikabaka) · [官网](https://github.com/royisme/pikabaka) · 个人维护

**桌面会议 AI 助手：实时转录翻译与主动建议卡**

Electron 桌面悬浮窗应用，面向上课、工作会议与日常通话：分别采集系统音频与麦克风（Rust 原生模块、回声消除），生成逐句转录与翻译；可配置场景简报后，由一个小型决策模型判断是否需要弹出建议卡（提问、术语解释、待核验声明、行动项）。内置可读转录、本地会议记录（SQLite）与 sqlite-vec 向量检索的会议 Agent，可选语音翻译（虚拟声卡+Fish Audio/ElevenLabs 语音）。模型与密钥自备，数据留在本地，无遥测。目前提供 macOS 13+ 发行包，Windows/Linux 尚无发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景简报驱动：卡片、回答与介入时机均跟随一次性的情境描述
- 独立采集系统音频与麦克风，逐句转录并附翻译
- sqlite-vec 本地向量检索历史会议的 Agent，可看截图、经批准后执行命令
- 语音翻译支持 Fish Audio/ElevenLabs 语音及自录克隆，附使用告知提示

## 适用场景

- 外语课程或讲座中看实时转录与术语卡
- 跨国客户通话中获取回答建议与翻译发言
- 会后按内容搜索和总结本地会议记录

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: Pika is an open-source desktop overlay: a small, translucent, always-on-top window you glance at for one to three s
> L76: Pika needs one speech-to-text service and one language model.
> L83: Speech services: Google Cloud Speech (default), Deepgram, Soniox, OpenAI Whisper, Groq Whisper, ElevenLabs, Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "royisme/pikabaka 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30"]
    y-axis "stars" 34 --> 46
    line [35, 36, 37, 38, 39, 40, 41, 42, 43, 45]
```

2026-12-01 35 → 2026-12-30 45（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b5424e42c048` · [字段定义](../../DATASET.md)*
