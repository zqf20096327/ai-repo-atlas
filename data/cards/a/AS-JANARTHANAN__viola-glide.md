# AS-JANARTHANAN/viola-glide

⭐ 4 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AS-JANARTHANAN/viola-glide) · 个人维护

**用语音/文本操控 Windows 与 Android 应用的开源 computer-use agent**

Viola Glide 是一个开源 computer-use agent：用户说或输入一次任务，它读取窗口控件名（无控件时看屏幕截图）并在真实 Windows 与 Android 应用中代为点击和输入，如操作 Blender 建模、DaVinci Resolve 调色、手机端启动视频项目。使用用户自己的 AI key（支持免费 key），聊天与设置留在本地 PC，无官方服务器与账号；对发送/删除/安装类操作先询问，Esc 两次可中止。Windows 提供安装包，手机装 APK 经 Wi-Fi 直连；当前为 beta。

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

- 语音或文本驱动，操控真实 Windows/Android 应用（支持英语与泰语）
- 支持 Google AI Studio 或 Groq 免费 key 接入
- 简单指令（如 scroll down）无需 AI 直接执行
- 危险操作前询问，Esc 两次全部停止，数据留在本地 PC

## 适用场景

- 说一句'打开 Chrome 进入下载页'让 agent 代为操作电脑
- 用语音让 agent 在 Blender 中逐步搭建场景
- PC 与手机经 Wi-Fi 配对后跨设备执行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Say or type a task once, and Glide does the clicking and typing in your real Windows and Android apps, with your ow
> L14: **Viola** is the app. **Glide** is the part of it that uses your screen. It is an open-source computer-use agent, f

## 星数曲线

```mermaid
xychart-beta
    title "AS-JANARTHANAN/viola-glide 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6a0c60db4425` · [字段定义](../../DATASET.md)*
