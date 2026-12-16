# rsxdalv/TTS-WebUI

⭐ 3,330 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**整合多种 TTS/音频生成模型的 WebUI**

基于 Gradio 与 React 的单一 WebUI，通过扩展机制集成数十个文本转语音、音乐/音频生成与音频转换模型（如 Bark、XTTSv2、GPT-SoVITS、CosyVoice、MusicGen、RVC 等）。默认安装部分模型，其余以扩展形式从界面内安装，每个引擎使用独立 venv。提供 winget 安装包、zip 二进制、源码构建与 Docker 部署，并暴露 OpenAI 兼容 API 供 SillyTavern、OpenWebUI 等调用。更新需手动操作，扩展间可能存在兼容性问题。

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

- 单一 Gradio + React WebUI 集成 30+ 语音/音频模型
- 扩展机制：非默认模型从界面内按需安装，各自独立 venv
- 提供 OpenAI 兼容 TTS API 端点（localhost:7778）
- 支持 winget 安装包、zip 二进制、源码与 Docker 多种安装方式

## 适用场景

- 在本地网页界面集中使用多个开源 TTS 模型生成语音
- 生成音乐/音频（MusicGen、Stable Audio、ACE-Step 等）
- 通过 OpenAI 兼容 API 给 SillyTavern、OpenWebUI 接入 TTS
- 使用 RVC/Demucs 等工具做声音转换与音频处理

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L1: TTS WebUI
> L37: ## Supported Models
> L170: Extensions are available to install from the webui itself, or using React UI. They can also be installed using the

## 星数曲线

```mermaid
xychart-beta
    title "rsxdalv/TTS-WebUI 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3312 --> 3331
    line [3313, 3314, 3315, 3316, 3317, 3318, 3317, 3318, 3317, 3319, 3321, 3322, 3323, 3324, 3327, 3329, 3330, 3330]
```

2026-11-17 3,313 → 2026-12-16 3,330（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9e3eb40df979` · [字段定义](../../DATASET.md)*
