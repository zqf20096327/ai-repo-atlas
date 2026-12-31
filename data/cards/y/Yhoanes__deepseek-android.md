# Yhoanes/deepseek-android

⭐ 14 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Yhoanes/deepseek-android) · [官网](https://yhoanes.github.io/deepseek-android/) · 个人维护

**在 Android 原生运行 DeepSeek 自主编码 IDE 的 APK**

将官方 DeepSeek Harness Desktop（@deepseek-ai/dsh）自主软件工程工作区以 91 MB 原生 ARM64 APK 形式运行于 Android 9+ 手机和平板：经 Linux 内核 execve() 直接执行，内嵌 Node.js v24 ARM64 运行时与 Rust ds-box Bionic 用户空间，不依赖 PRoot、云中继或 Gradle。提供与桌面版一致的代理会话、子代理、PTY 终端、文件 diff、离线 SenseVoice 语音输入，以及 17 个原生 MCP 插件。无需 Root；提供 GitHub Releases APK 安装与免 Gradle 源码构建两条路径，许可证为 BY-NC 非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过内核 execve() 与 Rust Zstandard 引导引擎原生执行，零 PRoot/PRoot 翻译开销
- 桌面级 DeepSeek 体验：多会话代理线程、Standard/Creator 模式、PTY 终端、文件 diff
- 17 个原生 ARM64 MCP 插件：Ghidra 逆向、GitHub、Chrome DevTools、Office 文档等
- DeepSeek 账户 PKCE OAuth 一键登录，并支持自定义 OpenAI/Anthropic 兼容模型

## 适用场景

- 在手机或平板上运行 DeepSeek 自主编码代理进行软件工程任务
- 在无桌面环境下通过移动设备访问 DeepSeek 桌面工作区
- 用 MCP 插件在移动端做逆向分析、GitHub 操作或 Office 文档生成

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **DeepSeek for Android (`v0.2.2-r8`)** brings the official **DeepSeek Harness Desktop (`@deepseek-ai/dsh`)** autono
> L42: |**Desktop-Identical DeepSeek Experience**|Runs the authentic `@deepseek-ai/dsh-web-app` & Cordis plugin architectu
> L44: |**PC-Parity DeepSeek PKCE OAuth & API Keys**|Full desktop onboarding parity (`DesktopOnboardingController`) suppor

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/deepseek-android 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-31"]
    y-axis "stars" 3 --> 15
    line [4, 5, 6, 5, 7, 8, 10, 11, 12, 13, 14, 14]
```

2026-12-02 4 → 2026-12-31 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7275a48f115b` · [字段定义](../../DATASET.md)*
