# samosa-ai-com/Gotcha

⭐ 32 · Kotlin · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/samosa-ai-com/Gotcha) · [官网](https://samosa-ai.com/gotcha) · 组织维护

**Android 全端侧 AI copilot：自然语言直接执行设备操作**

一个在 Android 11+ 手机上独立运行的 AI copilot 应用：LLM 读取用户请求与实时设备上下文，从 100+ 内置 Android 工具中选择并执行真实操作（通话、短信、日历、文件、定位、截屏理解等），以文本或语音回报。模型侧采用 BYOK：填任意 OpenAI 兼容 /chat/completions 端点的 API key/Base URL/模型名，密钥加密存于本机不同步，也可登录 Samosa AI 免带 key。安全机制含能力分级、敏感操作确认门、命令拒绝清单与只增审计日志；支持 Monitor 只读与 Operator 全权限两种模式、悬浮球语音、屏幕圈选 Lens，并可经 Termux 获得 Linux 用户态 shell。APK 从 GitHub Releases 安装，也可源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 设备控制工具：通话/短信/日历/文件/截屏自动化/root 等
- Monitor（只读 30 工具）与 Operator（执行自动化）双模式可随时切换
- 支持任意 OpenAI 兼容工具调用端点及本地 llama.cpp/LM Studio/Ollama 服务器
- 能力分级、确认门、拒绝清单与 append-only 审计日志的安全设计

## 适用场景

- 用一句话完成发短信、设闹钟、清理空间等日常手机操作
- 悬浮球语音通话方式操控任意前台应用
- 圈选屏幕内容进行复制、翻译或提问
- 通过 Termux 在手机上跑脚本、装包、用 Python/git

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The world's first open-source AI copilot for Android — fully on-device, turning natural language into real device 
> L17: Say *"text mom I'm running late"*, *"free up some space"*, or *"what's on my screen?"*. An LLM reads your request p

## 星数曲线

```mermaid
xychart-beta
    title "samosa-ai-com/Gotcha 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 26 --> 33
    line [27, 28, 30, 31, 32]
```

2026-11-20 27 → 2026-12-19 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bce674d142c6` · [字段定义](../../DATASET.md)*
