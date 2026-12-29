# shivatmax/hey-mint

⭐ 13 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/shivatmax/hey-mint) · [官网](https://hey-mint.pages.dev) · 个人维护

**Mac 刘海栏中的开源语音 AI 助手，代你点击和打字**

面向 Mac 用户的开源语音助手，常驻 MacBook 刘海栏：唤醒词 "Hey Mint" 后可听语音、看屏幕，并在应用中代为点击与输入，也提供听写、会议记录、剪贴板历史、视频剪辑等工具。语音固定走 Gemini Live，思考与屏幕任务可选 Claude、ChatGPT 或本地 Ollama。需要自备 Gemini key、Apple silicon 与 macOS 14.2+；危险操作先询问，可随时用 esc 两次停止。支持通过脚本或下载安装包安装，附加小应用可自行编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+屏幕+代操作：代用户点击、输入与浏览
- 语音走 Gemini Live，屏幕任务可选 Claude/ChatGPT/Ollama 本地模型
- 刘海栏宿主：日历、文件架、音乐控件与 22 种可编写 widget
- 附加小应用体系（Face ID 解锁、窗口布局、压缩、视频等）可自建并提交 PR

## 适用场景

- 用语音让助手代我在浏览器里搜机票、填表单
- 开会时在本机录音并生成会议纪要，不引入会议机器人
- 按住按键说话，把听写文本直接打进光标处
- 在刘海栏里看 Claude Code 正在做什么、何时需要我确认

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: Say “Hey Mint”. It talks back, sees your screen, and clicks and types for you.
> L109: |AI models|Gemini, Claude, ChatGPT, Ollama|OpenAI|–|
> L235: The voice is Gemini Live, so it needs the internet. Background agents and screen work can use a model on your Mac 

## 星数曲线

```mermaid
xychart-beta
    title "shivatmax/hey-mint 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `189a69b1d962` · [字段定义](../../DATASET.md)*
