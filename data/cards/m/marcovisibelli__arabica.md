# marcovisibelli/arabica

⭐ 4 · Swift · GPL-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/marcovisibelli/arabica) · [官网](https://marcovisibelli.github.io/arabica/) · 个人维护

**给 Mac 用户的本地实时字幕与翻译：任意应用语音转英文字幕**

macOS 菜单栏应用，通过 ScreenCaptureKit 捕获系统音频（无需虚拟声卡），经分段后在本地用 MLX 运行 Whisper large-v3 将 99 种语言语音翻译为英文字幕，浮层显示于任意应用之上；支持麦克风输入、录音并输出 transcript.txt/captions.srt/audio.wav。首启自动安装 Python 环境与约 3 GB 模型，之后可离线运行。仅支持 Apple Silicon（M1–M4）macOS 14.2+，Intel 与 Windows/Linux 不支持，未公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Whisper large-v3（MLX），音频不出设备、无需 API key
- ScreenCaptureKit 捕获系统音频，无需 BlackHole 等虚拟声卡
- 99 种语言→英文字幕，六种语言一键选择，其余自动检测或 CLI 指定
- 可选录音并生成同步 .srt 字幕与原文对照转录

## 适用场景

- 参加外语会议时在 Zoom/Teams/Meet 上看实时英文字幕
- 看外语视频时生成实时翻译字幕
- 听障人士为 Mac 上任意音频获取字幕
- 用麦克风为现场讲座或演讲生成字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L24: **Arabica** is a free **AI live translator for macOS**. It listens to the
> L214: |macOS 14.2 Sonoma, 15 Sequoia, 26 Tahoe on Apple Silicon (M1–M4)|✅ supported|

## 星数曲线

```mermaid
xychart-beta
    title "marcovisibelli/arabica 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a1fbef391d79` · [字段定义](../../DATASET.md)*
