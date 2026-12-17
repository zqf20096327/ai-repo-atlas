# notepower2k1/CapCap

⭐ 433 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/notepower2k1/CapCap) · [官网](https://capcap-3al.pages.dev/vi/) · 个人维护

**Windows 桌面短视频本地化配音工具：转录、翻译、TTS 一体化**

面向 Windows 的短视频本地化与配音应用，将语音识别（STT/OCR）、AI 翻译、字幕样式、语音生成（TTS）、多轨时间线编辑、预览与导出整合为单一项目流程。工作流分五步：准备→转录→AI 翻译→配音→导出。翻译后端可接 Gemini 2.5、GPT-4o、DeepSeek、Ollama（离线）及 Google/Bing 翻译；TTS 支持 ElevenLabs、Piper（离线）、Edge TTS、CapCut TTS 等。导出可自动选择 NVIDIA NVENC/Intel Quick Sync/AMD AMF 或 CPU 编码，并可导出为 CapCut Draft 项目继续剪辑。提供 Quality（libmpv 预览）与 Performance（静态帧+串行队列）两种模式，需安装 VC++ 2015–2022 运行库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五步流程：STT/OCR 转录→AI 翻译→TTS 配音→时间线编辑→导出
- 翻译后端可切换 Gemini/GPT-4o/DeepSeek/Ollama（离线）
- TTS 支持 ElevenLabs、Piper（离线）、Edge TTS、CapCut TTS、VieNeu 声音克隆
- 导出自动选择 NVENC/QSV/AMF/CPU 编码，可输出 CapCut Draft 项目

## 适用场景

- 将短视频字幕翻译并配音成其他语言
- 为 TikTok/Shorts 竖版视频批量做本地化
- 离线环境用 Ollama+Piper 完成转录与配音
- 导出 CapCut 草稿在剪辑软件中继续加工

## 场景标签

`语音合成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L20: **CapCap** là ứng dụng biên tập và bản địa hóa video tất-cả-trong-một dành cho Windows. Giúp tự động hóa toàn bộ qu
> L35: * 🔄 **Quy trình 5 bước trực quan:** Chuẩn bị → Chép lời (STT / OCR) → Dịch AI → Lồng tiếng (TTS) → Xuất video.
> L38: * 🧠 **Dịch thuật AI chuẩn ngữ cảnh & xưng hô:** Tích hợp Gemini 2.5, GPT-4o, DeepSeek, Ollama (offline) cùng Google

## 星数曲线

```mermaid
xychart-beta
    title "notepower2k1/CapCap 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 358 --> 438
    line [365, 366, 365, 364, 365, 387, 391, 396, 397, 399, 406, 412, 417, 421, 422, 424, 425, 428, 429, 430, 432]
```

2026-11-18 365 → 2026-12-17 432（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `14f0b8f2a72f` · [字段定义](../../DATASET.md)*
