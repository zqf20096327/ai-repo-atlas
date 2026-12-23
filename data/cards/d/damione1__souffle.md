# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 本地会议转写与听写应用，全程离线保护隐私**

面向 macOS（仅 Apple Silicon）的语音转文字应用：可向任意应用听写输入，实时转写会议并区分本人与他人语音，提供实验性的本地摘要与行动项生成，支持完整导出。STT 模型（Whisper、Parakeet、Kyutai）本地运行，无内置云服务、无需账号或 API key；另提供 MCP server 供 AI 助手接入。通过 Homebrew cask 或签名 dmg 安装，也可从源码构建（需 Rust、Xcode CLI、cmake）。采用 GPL v3 许可。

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

- 全程设备端运行的实时会议转写，可实时区分 Me 与 Them
- 向任意应用听写输入，无需云端与 API key
- 实验性本地摘要，生成决定与行动项
- 内置 MCP server，可被 AI 助手调用

## 适用场景

- 开会时在本地实时转写并区分发言人
- 离线向任意应用语音听写文字
- 无网络环境下生成会议摘要与行动项
- 通过 MCP 让本地 AI 助手读取转写内容

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L18:  Live meeting transcription running fully on-device, separating Me from Them in real time
> L8:  experimental on-device summaries with decisions and action items. No built-in cloud AI service, accounts or API key

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-23"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-24 27 → 2026-12-23 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5890b61dc9a7` · [字段定义](../../DATASET.md)*
