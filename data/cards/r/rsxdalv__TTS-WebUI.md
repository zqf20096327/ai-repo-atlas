# rsxdalv/TTS-WebUI

⭐ 3,327 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**集成多引擎的语音合成与音乐生成网页界面**

基于 Gradio 与 React 的单界面 WebUI，聚合文本转语音、音频/音乐生成与音频转换三类模型（如 Bark、XTTSv2、MusicGen、RVC、Demucs 等），多数模型以扩展形式从启动器按需安装到独立 venv。提供 winget 安装包、zip 二进制、源码与 Docker 四种途径；内置 OpenAI 兼容 API（localhost:7778），可接入 SillyTavern、OpenWebUI 等客户端。依赖各模型许可可能有所不同，代码库本身为 MIT。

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

- 聚合 40+ TTS、音乐生成与音频转换模型，多数以扩展按需安装
- 各引擎独立 venv 安装，互不污染
- 内置 OpenAI 兼容 TTS API（/v1/audio/speech）
- 支持 winget、zip 二进制、源码与 Docker 多种安装方式

## 适用场景

- 在本地网页界面中用多个 TTS 模型生成语音
- 用 MusicGen/ACE-Step 等模型生成音乐音频
- 把本地 TTS 接入 SillyTavern 或 OpenWebUI 做语音输出
- 用 RVC/Demucs 做变声与音轨分离

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L37: ## Supported Models
> L69: \* These models are not installed by default, instead they are available as extensions.
> L124: 4. Start the app, and install the engines you use from the Extensions page. Python, uv and ffmpeg are fetched into

## 星数曲线

```mermaid
xychart-beta
    title "rsxdalv/TTS-WebUI 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3311 --> 3328
    line [3312, 3313, 3314, 3315, 3316, 3317, 3318, 3317, 3318, 3317, 3319, 3321, 3322, 3323, 3324, 3327]
```

2026-11-13 3,312 → 2026-12-12 3,327（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `72132e4596eb` · [字段定义](../../DATASET.md)*
