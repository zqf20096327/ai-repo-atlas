# notepower2k1/CapCap

⭐ 429 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/notepower2k1/CapCap) · [官网](https://capcap-3al.pages.dev/vi/) · 个人维护

**Windows 视频本地化配音工具：STT→AI翻译→TTS→导出一条龙**

面向 Windows 的短视频本地化与配音桌面应用，将流程整合为 5 步工作流：准备→语音识别（STT/OCR）→AI 翻译→TTS 配音→导出视频。支持 16:9 与 9:16 自适应布局、多层时间线编辑（字幕/Logo/模糊/遮罩）、系列记忆（跨集复用角色称呼与术语）。导出可选 NVIDIA NVENC/Intel Quick Sync/AMD AMF/CPU 编码，并可导出为 CapCut Draft 项目。Quality 模式依赖 libmpv 预览，需 Visual C++ 2015–2022 运行库。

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

- 集成 Gemini 2.5、GPT-4o、DeepSeek、Ollama（离线）等多种翻译后端
- 支持 ElevenLabs、Piper（离线）、Edge TTS、CapCut TTS、VieNeu TTS 配音及 BGM 分离
- 导出自动选择 NVENC/Quick Sync/AMF/CPU 编码器，可导出 CapCut Draft
- 系列记忆功能跨集复用角色档案与称呼术语

## 适用场景

- 把长视频/影视内容翻译配音成 TikTok/Shorts/Reels 竖版视频
- 批量处理系列视频并保持角色称呼与术语一致
- 导出 CapCut Draft 继续二次剪辑

## 场景标签

`语音合成` `语音识别` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **CapCap** là ứng dụng biên tập và bản địa hóa video tất-cả-trong-một dành cho Windows. Giúp tự động hóa toàn bộ qu
> L27: * 🔄 **Quy trình 5 bước trực quan:** Chuẩn bị → Chép lời (STT / OCR) → Dịch AI → Lồng tiếng (TTS) → Xuất video.

## 星数曲线

```mermaid
xychart-beta
    title "notepower2k1/CapCap 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 358 --> 435
    line [365, 366, 365, 364, 365, 387, 391, 396, 397, 399, 406, 412, 417, 421, 422, 424, 425, 428, 429, 429]
```

2026-11-15 365 → 2026-12-14 429（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fb49a1bb1193` · [字段定义](../../DATASET.md)*
