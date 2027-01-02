# Yhoanes/hermes-android

⭐ 6 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Yhoanes/hermes-android) · [官网](https://yhoanes.github.io/hermes-android/) · 个人维护

**把 Nous Hermes 自治 AI Agent 以原生 ARM64 APK 跑在 Android 手机上**

将 Nous Research Hermes Agent（含 Desktop Webapp 与 GatewayRunner 后端）打包为自包含的 Android ARM64 原生 APK：通过 Rust+Zstd 引导从 APK 内存解包隔离的 glibc 2.44 + CPython 3.14.9 运行时（118 个预编译 aarch64 wheel），不经 PRoot/Termux 直接以内核 execve() 执行。提供 Portal 一键 OAuth 或自带 API key、Bots 多代理编排、Cron 定时任务、20+ 消息平台适配器、ARM64 MCP 插件 Hub 与 OTA 更新；密钥由 Android Keystore AES-256-GCM 保护。需 Android 9+、arm64-v8a、4GB 内存、1.2GB 存储空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 PRoot/Termux 的原生 ARM64 执行，隔离 glibc 2.44 + CPython 3.14.9 运行时
- 完整官方 Hermes Desktop Webapp + GatewayRunner（WS 流式、PTY 终端、Cron、多 Bot 编排）
- 20+ 消息平台适配器（Telegram/Discord/Slack/WhatsApp/Matrix/Signal 等）
- GitHub 同步的 ARM64 MCP 插件 Hub 与原生语音（STT + edge-tts）

## 适用场景

- 在 Android 手机/平板上本地运行自治 AI Agent 执行 shell 与 Python 任务
- 通过 Telegram/Discord 等消息平台远程连接设备上的 Agent
- 在移动端安装并运行 ARM64 MCP 插件（GitHub、Chrome DevTools、Ghidra 等）

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  Standalone Nous Research Hermes Agent (<code>v1.0.0</code> — The Olympus Release) autonomous AI agent, Gateway &amp
> L24: **Hermes Agent for Android (`v1.0.0-r1`)** brings the complete open-source **Nous Research Hermes Agent `v1.0.0` (T
> L42: |**Full Official Hermes Desktop Webapp + `GatewayRunner`**|Runs the authentic Nous Research browser-hosted Desktop 

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/hermes-android 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-12 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f6d5795fe7e7` · [字段定义](../../DATASET.md)*
