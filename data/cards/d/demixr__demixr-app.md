# demixr/demixr-app

⭐ 110 · Dart · MIT · 推送 2026-12-21 · [GitHub](https://github.com/demixr/demixr-app) · [官网](https://demixr.github.io/) · 组织维护

**在手机/桌面本地把歌曲分离成人声/鼓/贝斯/其他四轨的应用**

Demixr 是一个跨平台（Android/iOS/macOS）音乐源分离应用，在设备本地运行 Demucs v4（htdemucs）混合 Transformer 模型，将歌曲拆为人声、贝斯、鼓、其他四个音轨。解码、分块 overlap-add 与逆 STFT 在 Dart 层实现，仅卷积+Transformer 核心在模型运行时执行。支持从设备加载多种音频格式与 YouTube 下载，内置播放器可对各音轨静音/取消静音。提供 GPU（ExecuTorch）与 CPU（ONNX Runtime）两种可选后端；项目标注仍在开发中，功能未必完整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 Demucs v4 (htdemucs) 分离 4 音轨（Vocals/Bass/Drums/Other）
- 双后端可选：ExecuTorch GPU（CoreML/Vulkan）与 ONNX Runtime CPU
- 支持 mp3/wav/flac/m4a/ogg/opus 格式与 YouTube 下载
- 内置播放器支持逐轨静音及 CarPlay/Android Auto 车机播放

## 适用场景

- 在手机上离线把歌曲拆成伴奏与人声
- 制作卡拉OK音轨（人声降低至20%）
- 单独听或静音某一音轨进行练习/扒谱

## 场景标签

 · 领域:音频/移动应用

## 证据(README 行号)

> L3: > Music source separation on mobile
> L27: * Source separation in 4 different stems: `Vocals`, `Bass`, `Drums` and `Other`
> L33: The **demixing** uses Demucs v4 (htdemucs),

## 星数曲线

```mermaid
xychart-beta
    title "demixr/demixr-app 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 101 --> 111
    line [102, 103, 104, 105, 107, 108, 109, 110, 110]
```

2026-11-26 102 → 2026-12-25 110（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ce95e05c8b0a` · [字段定义](../../DATASET.md)*
