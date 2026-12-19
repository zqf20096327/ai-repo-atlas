# demixr/demixr-app

⭐ 108 · Dart · MIT · 推送 2026-12-11 · [GitHub](https://github.com/demixr/demixr-app) · [官网](https://demixr.github.io/) · 个人维护

**在手机上本地分离歌曲为人声/鼓/贝斯/其他四轨的应用**

基于 Flutter 的移动端音乐源分离应用，使用 Demucs v4 (htdemucs) 混合 transformer 模型，在 Android/iOS/macOS 上离线运行。解码、分块 overlap-add 与逆 STFT 在 Dart 中执行，卷积与 transformer 核心交给 ExecuTorch（CoreML/Vulkan GPU）或 ONNX Runtime（CPU）两种可选后端。支持从设备加载 mp3/wav/flac 等格式或从 YouTube 下载，内置播放器可逐轨静音，支持 Android Auto 与 CarPlay 车机播放。Android/macOS 提供 APK/DMG 安装包，iOS 需自行源码构建。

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

- 使用 Demucs v4 (htdemucs) 模型本地分离 4 轨，全程设备端推理
- 同一权重提供 ExecuTorch GPU 与 ONNX Runtime CPU 两种后端
- 内置播放器支持逐轨静音及 Karaoke/Instrumental 等预设混音
- 支持 Android Auto 与 Apple CarPlay 车机控制

## 适用场景

- 把设备里的歌曲离线分离出人声、鼓、贝斯伴奏
- 卡拉OK或伴奏练习时静音/调低某一轨
- 在车载系统中播放并切换分轨混音

## 场景标签

 · 领域:音频/移动应用

## 证据(README 行号)

> L3: > Music source separation on mobile
> L29: * Source separation in 4 different stems: `Vocals`, `Bass`, `Drums` and `Other`
> L35: The **demixing** uses Demucs v4 (htdemucs),

## 星数曲线

```mermaid
xychart-beta
    title "demixr/demixr-app 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-30", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 100 --> 109
    line [101, 102, 103, 104, 105, 107, 108]
```

2026-11-20 101 → 2026-12-19 108（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bd1d2bf9c85` · [字段定义](../../DATASET.md)*
