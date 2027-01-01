# Yhoanes/opencode-android

⭐ 54 · Java · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Yhoanes/opencode-android) · [官网](https://yhoanes.github.io/opencode-android/) · 个人维护

**在 Android 手机上本地运行 OpenCode 自主编程代理的 IDE 应用**

将 OpenCode v2.6.7 自主编程引擎以原生 ARM64 APK 形式移植到 Android：通过 Pure Bionic 链接器直接运行，不依赖 PRoot、Glibc 兼容层或 Termux；配套 SolidJS HTML/DOM 界面、原生 Rust PTY 守护进程与插件中心，可安装 18 个 ARM64 插件（MCP 服务器，含 Ghidra、GitHub 工具、视频生成等）。面向需要在移动设备上运行编程代理的开发者。限制：仅支持 arm64-v8a 设备，许可证为非商业使用。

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

- 原生 Bionic ARM64 运行 OpenCode v2.6.7 编程引擎，无 PRoot/Termux 依赖
- 插件中心提供 18 个原生 ARM64 MCP 插件（Ghidra 逆向、GitHub、视频生成等）
- 接入 75+ AI 提供商，含本地 Ollama 端点
- 提供预构建 APK 与无 Gradle 的源码构建管线

## 适用场景

- 在手机或平板上运行自主编程代理修改代码
- 在移动设备上使用 Ghidra 做 ELF/APK 逆向分析
- 本地 Ollama 端点离线驱动编程代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **OpenCode for Android (`v2.6.7-r1`)** pairs the latest **OpenCode v2.6.7** autonomous software engineering engine 
> L42: |**Pure Bionic `v2.6.7` Engine + Native HTML/DOM UI**|Native ARM64 single-binary server (`opencode serve --service`

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/opencode-android 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 58
    line [9, 13, 14, 15, 17, 20, 22, 25, 27, 28, 29, 30, 32, 38, 39, 41, 40, 43, 44, 47, 50, 54]
```

2026-12-03 9 → 2027-01-01 54（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f98f3a30b3f2` · [字段定义](../../DATASET.md)*
