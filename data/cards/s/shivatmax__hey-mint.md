# shivatmax/hey-mint

⭐ 20 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/shivatmax/hey-mint) · [官网](https://hey-mint.pages.dev) · 个人维护

**Mac 刘海 AI 语音助手：说句话即代你点击、打字、浏览**

运行于 MacBook 刘海处的开源 macOS 应用，集成语音助手、屏幕感知与应用内操作（点击、打字、浏览）。语音固定使用 Gemini Live，思考与屏幕任务可配 Claude、ChatGPT 或 Ollama，需用户自备 Gemini API key。附带 19 个可选小应用：听写、会议记录、Face ID 解锁、窗口布局、剪贴板历史、语音剪辑视频等，支持自写 Python/Swift 插件，并通过 MCP 向 Claude Code、Codex、Cursor 等 agent 提供屏幕操作。安装脚本或下载 dmg，支持源码构建。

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

- 语音唤醒后自动在浏览器与应用中点击、打字完成任务
- 刘海内置日历、文件架、音乐控制等组件，可自写插件
- 听写、会议记录、Face ID 眨眼解锁、剪贴板历史等 19 个小应用
- 通过 MCP 让 Claude Code 等 agent 调用屏幕操作，本地唤醒词不上传音频

## 适用场景

- 语音下达指令让助手代为搜索航班、填表单
- 开会时本地录制并自动生成会议纪要
- 监控 Claude Code 等 agent 进度并在需要确认时提醒
- 用一个应用替代刘海音乐/日历工具和窗口管理工具

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: Say “Hey Mint”. It talks back, sees your screen, and clicks and types for you.
> L118: |AI models|Gemini, Claude, ChatGPT, Ollama|OpenAI|–|
> L194: - **No Hey Mint server, account or analytics in the app.** Requests go straight from your Mac to the services they

## 星数曲线

```mermaid
xychart-beta
    title "shivatmax/hey-mint 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 21
    line [13, 19, 20, 20]
```

2026-12-27 13 → 2027-01-02 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `818050c770ec` · [字段定义](../../DATASET.md)*
