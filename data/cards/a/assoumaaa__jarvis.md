# assoumaaa/jarvis

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/assoumaaa/jarvis) · 个人维护

**Mac 上的开源语音助手：喊 Hey Jarvis 控制定时、音乐与智能家居**

面向 Mac 用户的开源语音助手，定位为 Alexa 的本地替代：唤醒词、语音识别与语音合成本地运行，文本送 LLM（经 Telnyx，默认 DeepSeek 模型）处理。基于 Pipecat 管线，提供定时器/iPhone 闹钟、Spotify 播放、Govee 灯/Samsung TV/SwitchBot 控制、浏览器读取等工具，工具为一个 Python 文件可自行扩展；支持偏好记忆与 T3 Code 代理后台任务。限制：仅 Apple silicon Mac，需 Telnyx API key，识别约需 2.5 GB 内存与回声消除音箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词、语音识别、语音合成全部本地运行，音频不出 Mac
- LLM 解析意图，无固定指令短语；工具为一个 Python 函数即可扩展
- 控制 Spotify、Govee 灯、Samsung TV、SwitchBot 与 Mac Shortcuts
- 语音偏好记忆跨重启保留，支持自定义克隆音色

## 适用场景

- 用语音设定计时器、iPhone 闹钟与提醒
- 喊话播放 Spotify 歌单并控制灯光电视
- 语音查询路线、价格并把结果读出来
- 把较大任务交给后台代理并在聊天里跟进

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Wake word, speech recognition and his voice run on your Mac.
> L73: |LLM|DeepSeek V4.1 Flash answers, or calls one of the tools below|Telnyx|
> L165: - **A Mac** with Xcode Command Line Tools (`xcode-select --install`). Speech recognition needs Apple silicon and

## 星数曲线

```mermaid
xychart-beta
    title "assoumaaa/jarvis 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7f03ada6916e` · [字段定义](../../DATASET.md)*
