# rsxdalv/TTS-WebUI

⭐ 3,317 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/rsxdalv/TTS-WebUI) · [官网](http://TTSWebUI.com/) · 个人维护

**聚合多种 TTS 与音频生成模型的 Gradio+React WebUI**

以 Gradio 与 React 双前端运行的 WebUI，将文本转语音、音频/音乐生成与音频转换工具整合在同一界面，支持 Bark、Tortoise、XTTSv2、MusicGen、RVC、Demucs 等数十个模型，多数以扩展形式经 pip 安装并提供内置扩展目录。启动器自动创建 conda/venv 环境，默认安装约 10.7 GB，每个模型另需 2-8 GB。提供 Windows 安装器、手动安装与 Docker 部署，并暴露 OpenAI 兼容 API 供 Silly Tavern、OpenWebUI 等客户端接入。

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

- 整合三类能力：TTS、音频/音乐生成、音频转换工具
- 扩展机制：非默认模型以 Python 包形式经 pip/内置安装器安装
- 提供 OpenAI 兼容 TTS API（/v1/audio/speech）供外部客户端调用
- 支持 winget 安装器、手动安装与 Docker（含 CUDA）部署

## 适用场景

- 在本地网页界面里集中使用多种 TTS 与音乐生成模型
- 给 Silly Tavern 或 OpenWebUI 配置本地 TTS 接口
- 用 RVC、Demucs 等工具做语音转换与音频分离

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L37: ## Supported Models
> L69: \* These models are not installed by default, instead they are available as extensions.
> L176: Internally, extensions are just python packages that are installed using pip. Multiple extensions can be installed

## 星数曲线

```mermaid
xychart-beta
    title "rsxdalv/TTS-WebUI 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3291 --> 3320
    line [3293, 3295, 3296, 3297, 3299, 3300, 3294, 3309, 3311, 3312, 3313, 3314, 3315, 3316, 3317, 3318, 3317, 3318, 3317, 3317]
```

2026-10-27 3,293 → 2026-11-29 3,317（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7a86e02deea3` · [字段定义](../../DATASET.md)*
