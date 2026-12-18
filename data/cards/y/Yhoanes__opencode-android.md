# Yhoanes/opencode-android

⭐ 30 · Java · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Yhoanes/opencode-android) · [官网](https://yhoanes.github.io/opencode-android/) · 个人维护

**把 OpenCode 自主编程 IDE 以原生 ARM64 APK 形式带到 Android 设备**

将 OpenCode v2 自主软件工程引擎与 Workbench UI 移植为 Android 原生 APK：不依赖 PRoot、glibc 兼容层或 Termux，直接以 Bionic linker 运行，内置 Rust PTY 守护进程、包管理器与插件中心，可安装 Rust MCP 工具（逆向、视频生成、GitHub、游戏开发等）。支持接入多家 AI 提供商与本地 Ollama，提供多会话工作区、文件 diff、LSP 诊断与自定义命令。许可为非商业+强制署名（BY-NC），并给出免 Gradle 的源码构建流程。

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

- 纯 Bionic 原生 ARM64 运行，零 PRoot/Termux/Glibc 依赖
- 原生插件中心提供多个 Rust MCP 服务器（含 335 工具的 Ghidra 逆向插件）
- 支持 75+ AI 提供商接入与多会话工作区
- 提供免 Gradle/Android Studio 的确定性源码构建流程

## 适用场景

- 在 Android 手机或平板上运行 AI 编程代理进行代码修改
- 在移动设备上通过 Ghidra MCP 工具做二进制逆向分析
- 无 PC 环境时在设备上安装并使用 Python/Rust/Node 工具链

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L24: **OpenCode for Android (`v2.4.2-r1`)** brings the full **OpenCode v2** autonomous software engineering engine and r
> L42: |**Pure Bionic `v2.4.2` Engine**|Native ARM64 single-binary server (`opencode serve --service`), supporting **75+ A
> L69: Connect **OpenAI**, **OpenCode Console / Go**, **Anthropic (Claude)**, **GitHub Copilot**, **Google Gemini**, **Ope

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/opencode-android 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 32
    line [5, 6, 9, 13, 14, 15, 17, 20, 22, 25, 27, 28, 29, 30, 30]
```

2026-11-30 5 → 2026-12-18 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8870a555b020` · [字段定义](../../DATASET.md)*
