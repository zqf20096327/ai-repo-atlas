# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 本地会议转录与听写工具，数据不出设备**

面向 macOS Apple Silicon 用户的语音工具：可在任意应用中听写输入，实时转录会议并区分说话人，提供实验性的设备端摘要（决策与行动项），内置 MCP server 供 AI 助手接入。本地运行语音识别与摘要，无内置云服务、账户或 API key。安装走 Homebrew cask 或签名 dmg，也可用 Rust + Xcode CLI + cmake 从源码构建。文档以英文和法文提供。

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

- 设备端实时会议转录，区分本人与他人语音
- 任意应用中的听写输入，可经语言模型改写后粘贴
- 实验性设备端会议摘要（决策与行动项）
- 内置 MCP server 与命令行

## 适用场景

- 开会时本地实时转录并保留纪要
- 在任意应用中语音输入文字
- 不联网环境下进行语音转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L7:  Dictate into any app, transcribe meetings that tell your voice from everyone else's, and get
> L18:  Live meeting transcription running fully on-device, separating Me from Them in real time

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-25"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-26 27 → 2026-12-25 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5cdf7c89f367` · [字段定义](../../DATASET.md)*
