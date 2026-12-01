# demixr/demixr-app

⭐ 103 · Dart · MIT · 推送 2026-11-24 · [GitHub](https://github.com/demixr/demixr-app) · [官网](https://demixr.github.io/) · 个人维护

**移动端音乐源分离应用：将歌曲拆为 4 个音轨**

基于 Flutter 的跨平台应用，在 Android/iOS/macOS 上对本地歌曲或 YouTube 下载的歌曲做音乐源分离，输出人声、贝斯、鼓、其他四个音轨，内置播放器可对各音轨静音/取消静音。分离核心使用 Demucs v4（htdemucs）模型，提供 ExecuTorch GPU 与 ONNX Runtime CPU 两种可下载后端；解码、分块重叠相加与逆 STFT 在 Dart 层运行。安装包格式为 Android APK 与 macOS dmg；iOS 版需自行从源码构建，未上架应用商店；项目声明仍在开发中。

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

- 使用 Demucs v4（htdemucs）混合 Transformer 模型做 4 音轨分离
- 双后端可选：ExecuTorch（CoreML/Vulkan GPU）与 ONNX Runtime（CPU）
- 支持 mp3/wav/flac/m4a/ogg/opus 等格式读取与 YouTube 下载
- 内置播放器可分别静音/取消静音各音轨

## 适用场景

- 把设备里的歌曲分离出人声、贝斯、鼓等音轨
- 从 YouTube 下载歌曲并做本地分离
- 练习或扒带时单独听某一音轨

## 场景标签

 · 领域:音频/移动应用

## 证据(README 行号)

> L3: > Music source separation on mobile
> L27: * Source separation in 4 different stems: `Vocals`, `Bass`, `Drums` and `Other`
> L33: The **demixing** uses Demucs v4 (htdemucs),

## 星数曲线

```mermaid
xychart-beta
    title "demixr/demixr-app 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-01"]
    y-axis "stars" 93 --> 104
    line [95, 94, 95, 98, 99, 101, 100, 101, 102, 103, 103]
```

2026-10-29 95 → 2026-12-01 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6a88d6d70c88` · [字段定义](../../DATASET.md)*
