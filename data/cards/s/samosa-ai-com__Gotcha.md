# samosa-ai-com/Gotcha

⭐ 34 · Kotlin · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/samosa-ai-com/Gotcha) · [官网](https://samosa-ai.com/gotcha) · 组织维护

**Android 全离端 AI 副驾驶：自然语言转为真实设备操作**

一个运行在 Android 手机上的自包含 AI 副驾驶应用，将自然语言请求转换为设备操作：LLM 读取用户指令与实时设备上下文，从 100+ 个内置 Android 工具（通话、短信、日历、文件、终端、定位等）中选择并执行。支持 OpenAI 兼容端点或 Samosa AI 服务，API key 加密存储在本机。提供 Monitor（只读）与 Operator（全权限）两种模式，内置敏感操作确认门、命令拒绝列表与审计日志。需 Android 11+，从 GitHub Releases 获取 APK 或用 gradlew 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100+ 内置设备控制工具，覆盖通话/短信/文件/终端/屏幕自动化等
- Monitor（30 工具只读）与 Operator（可执行）双模式，可对话中切换
- 支持任意 OpenAI 兼容 /chat/completions 端点及本地 llama.cpp/LM Studio/Ollama
- 安全机制：能力分级、敏感操作确认门、命令拒绝列表、追加式审计日志

## 适用场景

- 用语音或文字让手机代为完成发短信、设闹钟、清理空间等操作
- 圈选屏幕内容进行复制、翻译或提问（Screen Lens）
- 通过 Termux 集成在手机上运行 Linux shell、Python、git 等工具链
- 接入自有 MCP Server 扩展可用工具

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The world's first open-source AI copilot for Android — fully on-device, turning natural language into real device 
> L17: Say *"text mom I'm running late"*, *"free up some space"*, or *"what's on my screen?"*. An LLM reads your request p
> L51: * **🧰 100+ device-control tools** — calls, SMS, contacts, calendar, alarms, files, terminal, location, apps, clipbo

## 星数曲线

```mermaid
xychart-beta
    title "samosa-ai-com/Gotcha 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 26 --> 35
    line [27, 28, 30, 31, 32, 33, 34, 34]
```

2026-11-26 27 → 2026-12-25 34（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `04a8e25717d8` · [字段定义](../../DATASET.md)*
