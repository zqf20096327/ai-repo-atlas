# Yhoanes/opencode-android

⭐ 54 · Java · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Yhoanes/opencode-android) · [官网](https://yhoanes.github.io/opencode-android/) · 个人维护

**Android 原生 ARM64 的 OpenCode 自主编码 IDE 移植**

将 OpenCode v2.7.0 自主软件工程引擎（opencode serve --service）以纯 Bionic 方式打包为原生 Android ARM64 APK（com.oc.ide），配 SolidJS HTML/DOM 工作台 UI；不依赖 PRoot、Glibc 兼容层或 Termux，直接链接 /system/bin/linker64。提供 MCP 插件中心（18 个原生 ARM64 插件，含 Ghidra 逆向、视频生成、Godot/Unity 构建工具）、多会话工作区、文件 diff、LSP 诊断，支持 75+ AI 提供商接入。要求 Android 9.0+、ARM64、4GB RAM 起步，无需 root，提供预编译 APK 与免 Gradle 源码构建两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 PRoot/Termux：纯 Bionic linker64 原生执行 clang/rust/python/nodejs/git/ghidra/openjdk-21
- 18 个原生 ARM64 MCP 插件（335 个 Rust 工具，含 Ghidra 12.1.4 逆向、GitHub、Chromium DevTools 自动化）
- 多提供商接入（OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter/Ollama 等 75+）
- 集成终端 pkg 包管理、Shizuku/rish 支持、应用内 GitHub Releases OTA 更新

## 适用场景

- 在手机/平板上运行 AI 编码代理修改本地项目代码
- 在 Android 设备上做 ELF/APK 二进制逆向与反编译
- 无 PC 环境下从源码构建 APK 与管理开发工具链

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L24: **OpenCode for Android (`v2.7.0-r2`)** pairs the latest **OpenCode v2.7.0** autonomous software engineering engine 
> L42: |**Pure Bionic `v2.7.0` Engine + Native HTML/DOM UI**|Native ARM64 single-binary server (`opencode serve --service`
> L69: Connect **OpenAI**, **OpenCode Console / Go**, **Anthropic (Claude)**, **GitHub Copilot**, **Google Gemini**, **Ope

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/opencode-android 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 58
    line [13, 14, 15, 17, 20, 22, 25, 27, 28, 29, 30, 32, 38, 39, 41, 40, 43, 44, 47, 50, 54, 54]
```

2026-12-04 13 → 2027-01-02 54（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4172e489c0d` · [字段定义](../../DATASET.md)*
