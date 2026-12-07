# demixr/demixr-app

⭐ 103 · Dart · MIT · 推送 2026-12-06 · [GitHub](https://github.com/demixr/demixr-app) · [官网](https://demixr.github.io/) · 组织维护

**面向移动端用户的音乐源分离应用：将歌曲拆为人声/贝斯/鼓/其他四轨**

基于 Flutter 的音乐源分离应用，支持 Android（APK）、macOS（dmg），iOS 已实现但因 Apple 开发者账号费用未上架分发。功能包括从设备载入多种格式歌曲、从 YouTube 下载、分离为 4 个 stem、本地曲库与可逐轨静音的播放器，另支持 Android Auto/CarPlay 车机播放。分离核心使用 Demucs v4（htdemucs）模型，提供 ExecuTorch GPU 后端与 ONNX Runtime CPU 后端两种可选导出，解码与逆 STFT 在 Dart 侧运行。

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

- 使用 Demucs v4 (htdemucs) 模型在设备端分离 4 个 stem（人声/鼓/贝斯/其他）
- 同一模型权重提供 ExecuTorch GPU 与 ONNX Runtime CPU 两种后端可选下载
- 支持 mp3/wav/flac/m4a/ogg/opus 格式及 YouTube 下载
- Android Auto 与 Apple CarPlay 车机播放与卡拉OK/伴奏混音预设

## 适用场景

- 在手机上把歌曲拆成人声、鼓、贝斯等分轨
- 练习或翻唱时关闭人声生成卡拉OK伴奏
- 在车载系统上播放自选 stem 混音的歌曲

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: Music source separation is the task of decomposing music into its constitutive components, e. g., yielding separate
> L27: * Source separation in 4 different stems: `Vocals`, `Bass`, `Drums` and `Other`
> L33: The **demixing** uses Demucs v4 (htdemucs),

## 星数曲线

```mermaid
xychart-beta
    title "demixr/demixr-app 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-07"]
    y-axis "stars" 94 --> 104
    line [95, 98, 99, 101, 100, 101, 102, 103, 103]
```

2026-11-07 95 → 2026-12-07 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9818cd34eefe` · [字段定义](../../DATASET.md)*
