# Bebrazui/Re-Seek

⭐ 4 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Bebrazui/Re-Seek) · [官网](https://github.com/Bebrazui/Re-Seek/releases/latest) · 个人维护

**面向 DeepSeek 用户的 Android 原生客户端，含端内 Alpine shell agent**

以 Kotlin 与 Jetpack Compose 实现的 DeepSeek Android 原生客户端，直接走 SSE/WebSocket 协议，提供聊天、推理、联网搜索、文件上传与语音对话。内嵌 Alpine Linux proot shell agent 供模型执行命令与编辑文件，通过 Shizuku 控制手机 UI，支持数字助理悬浮窗、定时自动化、声明式 HTTPS 连接器、跨会话记忆与沙箱 HTML/SVG 预览。提供预编译 APK、Obtainium 安装与源码构建三条途径，仅支持 Android 8.0+ arm64 设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 Alpine proot shell agent，模型可在端内运行命令并生成文件工件
- Shizuku 手机控制：将 uiautomator dump 压缩为约 400 token 的 UI 索引图
- 全双工 WebSocket 语音模式与 DeepSeek 原生 TTS，无需第三方 API key
- 声明式 HTTPS 连接器包（GitHub/Gmail/日历/Notion/Telegram/Open-Meteo）

## 适用场景

- 在 Android 上以第三方开源客户端使用 DeepSeek 账号聊天与搜索
- 让 AI agent 在手机端内 shell 执行命令、编辑文件
- 通过 Shizuku 让模型自动化操作手机应用界面
- 配置定时自动化任务与多服务连接器

## 场景标签

`AI 助手` `语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Re:seek — native Android client for DeepSeek with an on-device Alpine agent
> L22: - **Alpine Linux `proot` Shell Agent:** Streamlined `shell`, `bg`, and `analys` tools inside an embedded `aarch64` 

## 星数曲线

```mermaid
xychart-beta
    title "Bebrazui/Re-Seek 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `685158de51a6` · [字段定义](../../DATASET.md)*
