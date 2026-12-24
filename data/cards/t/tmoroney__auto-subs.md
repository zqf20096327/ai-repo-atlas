# tmoroney/auto-subs

⭐ 4,717 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/tmoroney/auto-subs) · [官网](https://tom-moroney.com/auto-subs/) · 个人维护

**给视频剪辑者的本地离线字幕生成工具，直连剪辑软件**

本地运行的语音转字幕应用：将音频/视频转录为带时间戳的字幕，支持说话人分离标注、翻译、1000+ 语言，全部在本机推理，数据不上云。提供独立应用、CLI 两种使用方式，并通过脚本或 CEP 扩展与 DaVinci Resolve、Premiere Pro、After Effects 直接交互（字幕回传时间线/字幕轨/文本图层）。内置多套本地转录模型家族（Whisper、Moonshine、Parakeet、SenseVoice、Canary、Cohere Transcribe、GigaAM、Omni-ASR 等），由应用内 Model Manager 按需下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多套本地转录模型家族可选，含准确率/内存对照表
- 自动说话人分离与 VAD，支持按人设置字幕样式
- 直连 DaVinci Resolve 与 Adobe Premiere Pro/After Effects（CEP 扩展）
- 跨平台安装包：Windows/macOS/Linux，可 Homebrew 安装

## 适用场景

- 给本地视频文件快速生成 SRT 字幕导出
- 在 DaVinci Resolve / Premiere / After Effects 剪辑流程内直接生成并回传带样式字幕
- 需要离线处理、数据不出本机的转录场景

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Local-first AI subtitles. No cloud, no subscription, no data leaving your machine.
> L7: - 🎙️ **Speech to Subtitles:** Turns audio or video into accurate, timestamped subtitles. Pick from several AI models
> L91: AutoSubs ships with several local transcription model families. All run fully on-device — nothing is sent to the cl
> L187: AutoSubs can run as a standalone subtitle generator, connect directly to DaVinci Resolve, or communicate with Adob

## 星数曲线

```mermaid
xychart-beta
    title "tmoroney/auto-subs 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4598 --> 4726
    line [4608, 4617, 4623, 4626, 4628, 4634, 4639, 4646, 4652, 4653, 4658, 4659, 4666, 4669, 4672, 4676, 4679, 4689, 4692, 4696, 4699, 4702, 4704, 4708, 4713, 4714, 4716]
```

2026-11-25 4,608 → 2026-12-24 4,716（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8b65b64953c5` · [字段定义](../../DATASET.md)*
