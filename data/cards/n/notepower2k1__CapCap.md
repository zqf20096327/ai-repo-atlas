# notepower2k1/CapCap

⭐ 439 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/notepower2k1/CapCap) · [官网](https://capcap-3al.pages.dev/vi/) · 个人维护

**面向短视频创作者的 Windows 一体化本地化配音工具**

CapCap 是面向 Windows 的短视频本地化与配音桌面应用，提供五步工作流：字幕识别（OCR+STT 混合、多区域检测）、AI 翻译、TTS 配音、时间线编辑与导出。翻译可通过浏览器插件（Gemini/ChatGPT）、API（Google AI Studio、OpenAI、DeepSeek）或本地 Ollama 完成；配音支持 ElevenLabs、Piper（离线）、Edge TTS 等多引擎，并可经 ONNX Runtime 分离人声保留背景音乐。导出自动选择 NVIDIA NVENC/Intel QSV/AMD AMF/CPU 编码，也可导出为 CapCut Draft 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCR+STT 混合字幕识别，自动检测多字幕区域
- 翻译接入浏览器插件、多种 API 与离线 Ollama，带系列记忆与术语控制
- 多引擎 TTS 配音、人声分离保留 BGM、LUFS 响度标准化
- 导出自动适配 NVENC/Quick Sync/AMF/CPU 编码，可输出 CapCut Draft

## 适用场景

- 把 YouTube 横屏视频翻译配音后发布到 TikTok/Shorts
- 离线环境下用 Ollama 翻译和 Piper 生成配音
- 批量处理系列视频并复用角色声音与术语表
- 导出 CapCut 草稿继续精剪

## 场景标签

`语音合成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L20: **CapCap** là ứng dụng biên tập và bản địa hóa video tất-cả-trong-một dành cho Windows. Giúp tự động hóa toàn bộ qu
> L24: * 🔄 **Quy trình 5 bước trực quan:** Chuẩn bị → Chép lời (OCR + STT lai, tự nhận diện nhiều vùng phụ đề) → Dịch AI →

## 星数曲线

```mermaid
xychart-beta
    title "notepower2k1/CapCap 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 382 --> 444
    line [387, 391, 396, 397, 399, 406, 412, 417, 421, 422, 424, 425, 428, 429, 430, 432, 433, 435, 437, 438, 439, 439]
```

2026-11-26 387 → 2026-12-25 439（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8504001651c5` · [字段定义](../../DATASET.md)*
