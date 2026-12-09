# skttr87/getsu

⭐ 31 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/skttr87/getsu) · [官网](https://skttr87.github.io/getsu/) · 个人维护

**给 Windows 用户替代 Krisp 的本地 AI 降噪工具**

运行于麦克风与应用之间的实时噪声抑制工具：通过 80 Hz 低通滤波、RNNoise 神经网络与噪声门生成干净人声，经 VB-CABLE 虚拟声卡供 Discord、Steam、Zoom、OBS、游戏等应用读取，无需逐应用配置。提供 GUI 与独立的 getsu-cli 文件批处理降噪命令行。100% 离线运行、仅用 CPU、无遥测，Windows 10/11 专用，无 macOS/Linux 构建。安装器未签名，降噪延迟约 110 ms。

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

- 基于 RNNoise 的实时 CPU 降噪，实测约占用单核 2%
- 一个虚拟声卡让所有应用同时使用降噪后的人声
- getsu-cli 支持文件降噪、--music-mode、--auto-level 等选项
- 源码内含无网络连接的自检，音频不离开本机

## 适用场景

- 在没有独立显卡的工作或游戏电脑上开启语音降噪
- 同时为 Discord、Zoom、OBS 等多个应用提供降噪麦克风
- 离线批处理录音文件并导出清理后的 WAV

## 场景标签

 · 领域:音频/桌面工具

## 证据(README 行号)

> L1: # Getsu - Real-Time AI Noise Cancellation
> L6:  Getsu removes keyboard clicks, fan hum, room noise and background voices from your microphone, for Discord, Steam, 
> L168: Microphone > 80 Hz rumble filter > RNNoise (CPU) > noise gate > CABLE Output

## 星数曲线

```mermaid
xychart-beta
    title "skttr87/getsu 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-10 24 → 2026-12-09 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bc6046ab070d` · [字段定义](../../DATASET.md)*
