# enz0rd/notchly

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/enz0rd/notchly) · [官网](https://notchly.enz0rd.com) · 个人维护

**Linux/Win/macOS 本地语音助手：唤醒名呼叫，Ollama+Whisper+Piper 全本地**

以屏幕顶部动画 notch 为交互形态的本地语音助手：用户自定义唤醒名呼叫后，由 Ollama 本地模型思考并流式回答，Whisper（whisper.cpp）识别、Silero VAD 做端点检测，Supertonic/Piper 本地语音合成逐句朗读，支持六种语言混说。可打开应用、控制媒体、读写文件与日程、网络搜索并阅读页面，并在专属 AI 桌面区操作浏览器与应用。模型闲置自动卸载以降低常驻占用。提供 AppImage/.deb/.rpm 安装包与自动更新；偏好记忆等功能在以 Claude Code 为后端时关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义唤醒名 + Silero VAD 端点检测的本地语音交互
- whisper.cpp 识别、Ollama 推理、Supertonic/Piper 合成全部本地运行
- 六种语言混说，按句切换口音与回复语言
- AI 可搭建图形面板：图表、表格、搜索卡片、确认按钮等

## 适用场景

- 语音唤醒助手完成打开应用、查天气、设提醒等日常操作
- 本地隐私环境下跑离线语音问答与日程管理
- 让 AI 在独立桌面区代为浏览网页和填表单
- 多语言环境下用语音与助手混语交流

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L26: languages, runs on your own machine with Ollama, Whisper and Supertonic/Piper TTS.
> L39: Reconhecimento (whisper.cpp), IA (Ollama) e voz rodam localmente. Os modelos saem da memória

## 星数曲线

```mermaid
xychart-beta
    title "enz0rd/notchly 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f242f2b80f9` · [字段定义](../../DATASET.md)*
