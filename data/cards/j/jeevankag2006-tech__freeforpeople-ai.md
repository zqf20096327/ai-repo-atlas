# jeevankag2006-tech/freeforpeople-ai

⭐ 4 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jeevankag2006-tech/freeforpeople-ai) · 个人维护

**macOS 语音与屏幕桌面 AI agent：说话即操控电脑**

由 Swift 原生 macOS 菜单栏应用与 Python agent 后端组成的开源桌面助手：通过按键说话或键入请求，结合屏幕上下文由规划模型逐行生成命令，经安全门控后在 Mac 上执行点击、输入、滚动等操作。支持 Dry-run/Guide/Background/Drive 四种模式、应用级屏幕隐私控制、本地 Whisper 语音识别，并提供 CLI 与 MCP server 供其他 agent 调用。项目处于早期，源自 MIT 许可的 Freefall 项目；要求 Apple Silicon 与 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音+屏幕输入，规划模型逐行生成命令并流式执行
- 多模型接入：OpenAI、Anthropic、Gemini、OpenRouter、Ollama、vLLM 等兼容服务器，适配器均为 HTTP 客户端
- 本地语音识别（whisper.cpp，仅限 127.0.0.1 回环）与应用级屏幕捕获排除
- Dry-run 默认、Esc 两次全停、触碰键鼠即暂停的安全门控

## 适用场景

- 用语音让 Mac 完成查找联系人、打开应用等桌面操作
- 在云端模型之外用本地模型驱动桌面自动化以控制数据流向
- 让 Claude Code、Cursor 等 agent 通过 MCP 观察屏幕并下发任务
- 先 dry-run 预览命令再实际执行，降低误操作风险

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source voice and screen assistant for macOS, with flexible AI model providers and user-controlled desktop au
> L23: FreeForPeople AI combines a native Swift macOS interface with a Python agent backend. It is designed to understand 
> L83: - **Native macOS app.** A menu-bar app with push to talk (hold the talk shortcut, ⌃Space by default), an on-screen 

## 星数曲线

```mermaid
xychart-beta
    title "jeevankag2006-tech/freeforpeople-ai 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f44cd7068783` · [字段定义](../../DATASET.md)*
