# codeWithNitish01/OpenUltron

⭐ 1,478 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows 本地优先的语音 AI 助手，支持语音控制电脑**

面向 Windows 10/11 用户的免费开源语音助手，包含两部分：Ultron 语音助手（离线唤醒词、离线语音转文本、语音 ID 只响应主人声音）和 Pilot 模式（语音驱动的桌面自动化，读取屏幕按钮名称并点击）。默认使用免费 NVIDIA Nemotron 与 OpenRouter 模型，断网时回退到本地 Ollama 模型。需要 uv、Node.js 22+ 与麦克风；桌面功能限 Windows，服务器/CLI/HUD 也可在 macOS/Linux 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音 ID 区分主人与其他人的声音（如电视、旁人）
- 离线唤醒词与离线语音转文本，语音链路可完全本地运行
- Pilot 模式通过读取屏幕按钮名称实现语音操控 Windows 应用与网站
- 危险操作前需确认，按两次 Esc 或移动鼠标即停止

## 适用场景

- 语音查询天气、日程、邮件并设置提醒
- 语音操控浏览器与桌面应用完成任务
- 不希望语音数据离开本机的隐私场景

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Talk to your PC. It answers. Then it does the work.
> L44: - 🎙️ **A real voice assistant.** Offline "Ultron" wake word, offline speech-to-text, spoken answers in a second or 
> L45: - 🖱️ **An AI that drives your PC.** Pilot reads the buttons on screen by name, the way a screen reader does, and cl

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 1625
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478]
```

2026-12-02 4 → 2026-12-19 1,478（+1,474）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3cb65cfa3540` · [字段定义](../../DATASET.md)*
