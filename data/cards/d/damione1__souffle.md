# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 本地会议转写与听写工具，无需云与 API key**

面向 macOS（Apple Silicon）的本地语音转文字应用：可向任意应用听写输入、实时转写会议并通过声纹区分说话人（Me/Them），提供实验性的本地摘要与行动项生成。全部处理在设备端完成，无内置云 AI 服务、无账号与 API key。技术栈为 Rust + Slint，附带 MCP server 供 AI 助手接入，支持 Homebrew 安装、dmg 下载或源码构建。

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

- 设备端实时会议转写，区分说话人 Me/Them
- 任意应用内的本地听写，可用语言模型改写后粘贴
- 实验性本地摘要与决策/行动项提取
- 内置 MCP server 与命令行，供 AI 助手接入

## 适用场景

- 会议中实时转写并区分自己和他人发言
- 不想用云服务时在本地完成语音输入与纪要
- 把转写和摘要通过 MCP 接入自己的 AI 助手

## 场景标签

 · 领域:语音转写/生产力工具

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L7:  Dictate into any app, transcribe meetings that tell your voice from everyone else's, and get
> L18:  Live meeting transcription running fully on-device, separating Me from Them in real time

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-29 29 → 2026-12-28 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `47721c279a0c` · [字段定义](../../DATASET.md)*
