# rsxdalv/TTS-WebUI

⭐ 3,323 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**聚合多款 TTS 与音乐生成模型的 Web 界面**

基于 Gradio 与 React 的单一网页界面，通过扩展机制集成多种模型：文本转语音（Bark、XTTSv2、CosyVoice、GPT-SoVITS、Piper、Kokoro 等数十款）、音频/音乐生成（MusicGen、Stable Audio、ACE-Step 等）与音频转换工具（RVC、Demucs、Whisper 等）。带 * 的模型默认不安装，作为扩展按需装入各自 venv，每个引擎需额外 2-8 GB 空间。提供 Windows 安装器、zip 发行版、源码构建与 Docker 部署，并可启动 OpenAI 兼容 API 供 SillyTavern、OpenWebUI 等客户端调用。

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

- 单一界面集成 30+ 语音/音频/音乐生成模型
- 扩展按需安装，每个引擎独立 venv 隔离
- 提供 OpenAI 兼容 TTS API 端点（/v1/audio/speech）
- 支持 Windows 安装器、zip、源码与 Docker 多种部署方式

## 适用场景

- 在本地网页界面里生成语音和音乐
- 给 SillyTavern 或 OpenWebUI 接入本地 TTS 服务
- 按需安装不同 TTS 引擎做语音克隆与转换

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L37: ## Supported Models
> L69: \* These models are not installed by default, instead they are available as extensions.
> L164: Internally, extensions are just python packages that are installed using pip. Multiple extensions can be installed

## 星数曲线

```mermaid
xychart-beta
    title "rsxdalv/TTS-WebUI 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 3308 --> 3324
    line [3309, 3311, 3312, 3313, 3314, 3315, 3316, 3317, 3318, 3317, 3318, 3317, 3319, 3321, 3322, 3323, 3323]
```

2026-11-10 3,309 → 2026-12-09 3,323（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `128ab74f640a` · [字段定义](../../DATASET.md)*
