# mikeoliphant/neural-amp-modeler-lv2

⭐ 565 · C++ · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/mikeoliphant/neural-amp-modeler-lv2) · 个人维护

**给吉他手/音乐人：用神经网络模型回放音箱音色的 LV2 插件**

基于 NeuralAudio 引擎的 LV2 插件，加载 .nam 等神经网络放大器模型文件进行实时音频播放，供 DAW/LV2 宿主调用。无自定义界面，依赖宿主支持 atom:Path 参数选择模型（Reaper 6.82+、Carla、Ardour 可用）。支持 NAM A1/A2 与 RTNeural keras json 模型；需以模型训练采样率运行音频宿主（通常 48kHz），放大器模型需外接脉冲响应模拟箱体。通过 git clone 与 cmake 从源码编译，Linux/macOS/Windows 均可构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NAM A1/A2 与 RTNeural keras json（如 Aida-X 所用）模型
- 基于 NeuralAudio 引擎加载 .nam 模型实时播放
- 支持偶数倍采样率过采样与静音智能旁路选项
- Linux/macOS/Windows 源码构建，可选处理器本地架构优化

## 适用场景

- 在 Reaper/Carla/Ardour 等宿主中加载 NAM 音箱模型录音或排练
- 在 DAW 中以插件形式获得神经网络放大器音色并接脉冲响应做箱体
- 用 Tone3000 提供的模型库在演出/录音中回放放大器音色

## 场景标签

 · 领域:音频/音乐制作

## 证据(README 行号)

> L3: LV2 plugin for neural network machine learning amp model playback using the NeuralAudio engine.
> L28: The plugin supports both Neural Amp Modeler (NAM) models (both A1 and A2) and RTNeural keras json models (like thos

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/neural-amp-modeler-lv2 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 552 --> 566
    line [553, 554, 555, 557, 558, 559, 560, 561, 562, 563, 564, 565, 565]
```

2026-11-24 553 → 2026-12-23 565（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0f963fcd37a` · [字段定义](../../DATASET.md)*
