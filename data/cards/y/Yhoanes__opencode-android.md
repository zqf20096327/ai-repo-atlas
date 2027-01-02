# Yhoanes/opencode-android

⭐ 54 · Java · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Yhoanes/opencode-android) · [官网](https://yhoanes.github.io/opencode-android/) · 个人维护

**在 Android 上原生运行 OpenCode 自主编程 IDE 的 ARM64 应用**

将 OpenCode 自主软件工程引擎（opencode serve --service）与 SolidJS HTML/DOM 工作台 UI 打包为独立 Android APK，不依赖 PRoot、Glibc shim 或 Termux，直接以 Android Bionic linker 执行 clang、rust、python、nodejs 等。内置 Rust MCP 服务器插件目录（含 Ghidra 逆向、GitHub 工具、视频生成、Godot/Unity 构建等）、多 AI 提供商接入、OTA 更新与 Shizuku 提权。面向需要在 Android 手机/平板上进行代理式编码的用户。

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

- 100% 纯 Bionic 原生 ARM64 执行，零 PRoot/Termux 依赖
- 18 个原生 Rust MCP 插件，含 335 工具的 Craft Anything + Ghidra 插件
- 接入 OpenAI/Anthropic/Gemini/DeepSeek/Ollama 等 75+ AI 提供商
- 无需 Gradle 的确定性源码构建管线，可在设备上编译

## 适用场景

- 在无电脑时用手机运行自主编码代理修改项目代码
- 在 Android 设备上运行 Ghidra 做二进制反编译
- 通过插件在移动端构建 Godot/Unity 游戏 APK

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L24: **OpenCode for Android (`v2.7.0-r1`)** pairs the latest **OpenCode v2.7.0** autonomous software engineering engine 
> L42: |**Pure Bionic `v2.7.0` Engine + Native HTML/DOM UI**|Native ARM64 single-binary server (`opencode serve --service`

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8658aa613679` · [字段定义](../../DATASET.md)*
