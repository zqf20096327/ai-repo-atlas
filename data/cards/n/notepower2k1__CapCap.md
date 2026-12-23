# notepower2k1/CapCap

⭐ 439 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/notepower2k1/CapCap) · [官网](https://capcap-3al.pages.dev/vi/) · 个人维护 · 中文 README

**面向短视频创作者的 Windows 一站式视频本地化与配音工具**

CapCap 是一款 Windows 桌面应用，将语音识别（OCR+STT 混合、自动识别字幕区域）、AI 翻译、字幕样式、TTS 配音、时间线编辑、预览与视频导出整合为 5 步项目流程，支持 16:9 与 9:16 两种界面。翻译可经浏览器（Gemini/ChatGPT 扩展）、API 或 Ollama 离线完成；配音支持 ElevenLabs、Piper 离线、Edge TTS 等，并自动分离人声与背景音乐。导出可选 NVIDIA NVENC/Intel QSV/AMD AMF/CPU 编码，也可导出为 CapCut 草稿继续剪辑。安装需 Visual C++ Redistributable（libmpv 依赖）。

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

- OCR+STT 混合转录并自动识别多个字幕区域
- AI 翻译支持浏览器扩展、API（Google AI Studio/OpenAI/DeepSeek）与 Ollama 离线多通道
- 多音源 TTS 配音（ElevenLabs/Piper/Edge TTS 等）并自动分离人声保留 BGM
- 导出自动选择 NVENC/QSV/AMF/CPU 编码，支持导出 CapCut 草稿

## 适用场景

- 把视频转录并翻译成其他语言的字幕
- 为翻译后的字幕生成多音色配音完成本地化
- 竖屏短视频（TikTok/Shorts/Reels）的批量本地化生产
- 导出 CapCut 草稿在剪辑软件中继续加工

## 场景标签

`语音合成` `语音识别` `OCR` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L20: **CapCap** là ứng dụng biên tập và bản địa hóa video tất-cả-trong-một dành cho Windows. Giúp tự động hóa toàn bộ qu
> L24: * 🔄 **Quy trình 5 bước trực quan:** Chuẩn bị → Chép lời (OCR + STT lai, tự nhận diện nhiều vùng phụ đề) → Dịch AI →
> L25: * 🧠 **Dịch thuật AI & Bộ nhớ series:** Dịch trực tiếp qua trình duyệt (tiện ích Gemini / ChatGPT), API (Google AI S

## 星数曲线

```mermaid
xychart-beta
    title "notepower2k1/CapCap 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 357 --> 446
    line [364, 365, 387, 391, 396, 397, 399, 406, 412, 417, 421, 422, 424, 425, 428, 429, 430, 432, 433, 435, 437, 438, 439]
```

2026-11-24 364 → 2026-12-23 439（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2eb60be5c906` · [字段定义](../../DATASET.md)*
