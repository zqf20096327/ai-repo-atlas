# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 端本地会议转写与语音输入应用，无云端依赖**

面向 macOS（Apple Silicon）的本地语音转文字应用：可向任意应用听写输入，实时转写会议并区分本人与他人语音，提供实验性的本地摘要与行动项生成；不内置云 AI 服务，无需账号或 API 密钥。用 Rust 与 Slint 构建，包含引擎、MCP server 与 Swift 辅助组件，可通过 Homebrew cask 或签名 .dmg 安装，也可从源码构建（需 Rust、Xcode 命令行工具、cmake）。文档提供英文与法文版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全在设备端运行的实时会议转写，区分 Me 与 Them
- 向任意应用听写输入
- 实验性的本地摘要与行动项生成
- 内置 MCP server 供 AI 助手接入

## 适用场景

- 在 Mac 上离线转写会议内容并生成摘要
- 在任意应用中用语音听写代替打字
- 隐私敏感场景下无需 API key 的本地语音识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L7:  Dictate into any app, transcribe meetings that tell your voice from everyone else's, and get
> L8:  experimental on-device summaries with decisions and action items. No built-in cloud AI service, accounts or API key

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-22"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-23 27 → 2026-12-22 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d76877b2c327` · [字段定义](../../DATASET.md)*
