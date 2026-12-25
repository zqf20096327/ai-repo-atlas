# Yhoanes/opencode-android

⭐ 40 · Java · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Yhoanes/opencode-android) · [官网](https://yhoanes.github.io/opencode-android/) · 个人维护

**在 Android 手机上原生运行的 OpenCode 自主编码 IDE**

将 OpenCode v2.6.4 自主软件工程引擎以原生 ARM64 APK 形式部署到 Android 设备：通过 Rust PTY 守护进程与本地服务进程对接引擎，前端为 SolidJS HTML/DOM 工作台界面。采用纯 Android Bionic 链接方式运行，不依赖 PRoot、glibc 兼容层或 Termux；提供插件中心安装 18 个 ARM64 Rust MCP 插件、75+ AI 提供商接入、多会话工作区、文件 diff 与 LSP 诊断。要求 Android 9.0+、arm64-v8a、4GB 内存；许可为非商业 + 强制署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Bionic ARM64 原生运行，零 PRoot / glibc / Termux 依赖
- 内置 18 个原生 ARM64 Rust MCP 插件（GitHub 工具、Ghidra 反编译、Chromium 自动化等）
- 支持 75+ AI 提供商，含本地 Ollama 端点
- 支持从 GitHub Releases OTA 更新及 Gradle-free 源码构建

## 适用场景

- 在手机或平板上运行 OpenCode 编码代理进行软件开发
- 在移动设备上本地反编译分析 ELF/APK 二进制
- 通过 ADB 桥与 Shizuku 在无 root 设备上执行 shell 级操作
- 离线生成 AI 视频/管理 Godot、Unity 项目文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **OpenCode for Android (`v2.6.4-r1`)** pairs the latest **OpenCode v2.6.4** autonomous software engineering engine 
> L42: |**Pure Bionic `v2.6.4` Engine + Native HTML/DOM UI**|Native ARM64 single-binary server (`opencode serve --service`
> L69: Connect **OpenAI**, **OpenCode Console / Go**, **Anthropic (Claude)**, **GitHub Copilot**, **Google Gemini**, **Ope

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/opencode-android 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 44
    line [5, 6, 9, 13, 14, 15, 17, 20, 22, 25, 27, 28, 29, 30, 32, 38, 39, 41, 40, 40]
```

2026-11-30 5 → 2026-12-25 40（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ddd529137b58` · [字段定义](../../DATASET.md)*
