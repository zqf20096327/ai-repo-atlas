# rsxdalv/TTS-WebUI

⭐ 3,343 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**集成本地 TTS/音频生成模型的一体化 Web 界面**

以 Gradio+React 构建的语音合成与音频生成 Web 界面，支持 20 余个 TTS 模型（Bark、XTTSv2、GPT-SoVITS、CosyVoice、Kokoro 等）、音乐/音频生成模型（MusicGen、Stable Audio、ACE-Step）及音频工具（RVC、Demucs、Vocos）。扩展以独立 venv 的 Python 包形式按需安装，每个模型额外占 2-8 GB。内置 OpenAI 兼容 TTS API，可接入 SillyTavern、OpenWebUI 等客户端。提供 Windows 安装器、zip、源码与 Docker 部署路径。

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

- 支持 20+ 文本转语音、音乐生成与音频转换模型，多数以扩展形式按需安装
- 内置 OpenAI 兼容 TTS API（/v1/audio/speech），可对接 SillyTavern、OpenWebUI、text-generation-webui
- 每个引擎运行在独立 venv，扩展通过界面或 pip 安装
- 提供 winget 安装器、zip、Go 启动器源码构建与 Docker Compose 多种部署方式

## 适用场景

- 在本地界面中生成语音与音乐音频
- 为 SillyTavern / OpenWebUI 等客户端提供 OpenAI 兼容的本地 TTS API
- 用 RVC、Demucs 等工具做声音转换与音轨分离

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3315 --> 3345
    line [3317, 3319, 3321, 3322, 3323, 3324, 3327, 3329, 3330, 3331, 3332, 3333, 3334, 3336, 3337, 3340, 3342, 3343]
```

2026-12-01 3,317 → 2026-12-30 3,343（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4917e1556d63` · [字段定义](../../DATASET.md)*
