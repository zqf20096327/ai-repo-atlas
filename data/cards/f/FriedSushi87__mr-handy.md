# FriedSushi87/mr-handy

⭐ 6 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/FriedSushi87/mr-handy) · 个人维护

**Windows 桌面 AI 语音/视觉管家：语音对话、PC 控制与后台 agent**

面向 Windows 10/11 的开源桌面 AI 助手，以浮动机器人管家形态提供语音对话、屏幕高亮指示与后台 agent。三种主模式：Gemini 4 Live、OpenRouter/OpenAI 外部 provider、经 LM Studio 的本地 Qwen4 离线模式（$0），含自动 failover 与 12 模式智能路由。集成 Windows-MCP 进行应用与窗口控制，内置 faster-whisper 本地语音识别、英式神经 TTS 与本地唤醒词。提供安装包与便携版 exe，开发者可从源码构建（Node.js 20+）。当前为 alpha 版，安装包未签名会触发 SmartScreen 提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Gemini 4 Live / OpenRouter / 本地 Qwen4 三模式切换与自动 failover
- Windows-MCP PC 控制：UIA + Set-of-Mark + 批量动作，含双 Esc 杀开关
- 100% 本地 faster-whisper 语音识别与 $0 英式神经 TTS、本地唤醒词
- Workshop 无限画布：可交互 HTML 小组件、项目板与一键导出 HTML

## 适用场景

- 语音指挥 PC 完成打开应用、播放音乐、窗口管理等日常操作
- 让后台 Builder agent 生成代码/HTML 小组件并钉在画布上
- 无网络或不想付 API 费用时的完全离线本地模型使用
- 用语音高亮指引他人定位界面上的按钮

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11:  An open-source, Skydive-inspired voice, vision &amp; multi-agent desktop co-pilot for Windows—styled as a floating
> L35: - **3-Way Main Mode Cycling + Full OpenRouter Parity & Automatic Failover:** Switch effortlessly between **Online G

## 星数曲线

```mermaid
xychart-beta
    title "FriedSushi87/mr-handy 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef517f757105` · [字段定义](../../DATASET.md)*
