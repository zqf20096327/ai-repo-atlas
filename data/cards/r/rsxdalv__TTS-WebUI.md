# rsxdalv/TTS-WebUI

⭐ 3,336 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**整合多种 TTS 与音频生成模型的统一 WebUI**

基于 Gradio 与 React 的语音合成与音频生成界面，将数十个模型（Bark、XTTSv2、GPT-SoVITS、CosyVoice、Kokoro、MusicGen、Stable Audio、RVC、Demucs 等）按文本转语音、音乐/音频生成、音频转换工具三类整合到单一界面。各引擎以扩展形式安装，每个引擎使用独立 venv，通过 winget 安装器、zip 二进制、源码构建或 Docker 运行。内置 OpenAI 兼容 TTS API（localhost:7778），可对接 SillyTavern、OpenWebUI 等客户端。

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

- 整合 30+ 个 TTS、音乐生成与音频转换模型于单一 WebUI
- 每个引擎安装到独立 venv，通过扩展页面按需安装
- 内置 OpenAI 兼容 API，可接入 SillyTavern / OpenWebUI
- 支持 winget、zip、源码与 Docker 多种安装方式

## 适用场景

- 在本地一个界面里用多个 TTS 模型生成语音
- 给 SillyTavern 角色扮演配置语音合成
- 用 RVC / Demucs 做声音转换与音轨分离
- 用 MusicGen / ACE-Step 生成音乐

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L34: ## Supported Models
> L36: |Text-to-speech|Audio/Music Generation|Audio Conversion/Tools|
> L201: 1. Install the engine you want to use (for example Kokoro) from the Extensions page. The OpenAI-compatible API its

## 星数曲线

```mermaid
xychart-beta
    title "rsxdalv/TTS-WebUI 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3316 --> 3337
    line [3318, 3317, 3318, 3317, 3319, 3321, 3322, 3323, 3324, 3327, 3329, 3330, 3331, 3332, 3333, 3334, 3336, 3336]
```

2026-11-24 3,318 → 2026-12-23 3,336（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `08f429288aea` · [字段定义](../../DATASET.md)*
