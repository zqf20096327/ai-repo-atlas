# huecoder/MD3-Agent

⭐ 64 · Kotlin · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/huecoder/MD3-Agent) · 个人维护

**开源 Android AI 助手：让模型直接操作手机**

面向 Android 10+ 的开源 AI 助手应用，用户可直接获得模型生成的回答与操作。核心机制为 Phone use——通过截图读取屏幕、执行点击/输入/滑动并暂停等待用户确认；内置 35 个工具（网页搜索、文件读写、Python/Shell 执行、长期记忆、提醒/闹钟等），带 Agent 运行时（上下文压缩、工具权限、文件 diff 回滚、后台命令）。模型接入支持 ChatGPT 登录或 OpenAI/Anthropic/Gemini 及 OpenAI 兼容服务器的 API key。分发以 APK 形式提供，另可从源码构建（需 JDK 17、Rust Android 工具链、Android SDK 37）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Phone use：模型经截图与屏幕元素操作手机，含暂停等待用户输入
- 内置 35 个工具，含 Python 运行时、Shell、长期记忆与本地提醒
- Agent 运行时：上下文压缩、工具权限、锁屏保护、文件 diff 回滚
- 支持 ChatGPT 登录及 OpenAI/Anthropic/Gemini/OpenAI 兼容服务器 API key

## 适用场景

- 在手机上让 AI 助手代为执行点击、输入、打开应用等操作
- 通过语音或悬浮窗在任意界面调用助手与离线语音识别
- 在设备上运行 Python 脚本、Shell 命令并管理文件 diff

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Open-source AI assistant for Android.
> L29: - **Phone use**: lets models operate your phone with screenshots and pauses for user input.
> L30: - **Models**: ChatGPT sign-in or API keys for OpenAI, Anthropic, Gemini, and OpenAI-compatible servers.

## 星数曲线

```mermaid
xychart-beta
    title "huecoder/MD3-Agent 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 36 --> 66
    line [38, 39, 41, 42, 44, 46, 47, 48, 49, 51, 53, 54, 55, 56, 58, 59, 62, 64]
```

2026-11-29 38 → 2026-12-28 64（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `90728d2af7ff` · [字段定义](../../DATASET.md)*
