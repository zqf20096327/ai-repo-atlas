# skttr87/getsu

⭐ 36 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/skttr87/getsu) · [官网](https://skttr87.github.io/getsu/) · 个人维护

**Windows 实时 AI 麦克风降噪工具，本地离线运行**

Getsu 位于麦克风与应用之间，通过 VB-CABLE 虚拟声卡向 Discord、Steam、Zoom、OBS 及游戏输出降噪后的语音，一次配置对所有应用生效。处理链路为 80 Hz 低通滤波 → RNNoise 神经网络 → 噪声门，全部在 CPU 上运行，不使用 GPU，README 称无任何网络连接。附带的 getsu-cli 可离线清理音频文件，支持音乐模式、自动电平、JSON 帧级日志等选项。仅支持 Windows 10/11 64 位，无 macOS/Linux 版本；安装包未做代码签名。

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

- 基于 RNNoise 的实时降噪，约 2% 单核 CPU 占用，不使用 GPU
- 通过 VB-CABLE 虚拟声卡对全部应用同时生效，无需逐应用插件
- 100% 离线运行，源码内置无网络连接的测试
- getsu-cli 命令行批量清理音频文件，带音乐模式与帧级 JSON 日志

## 适用场景

- 和语音队友开黑时去掉机械键盘声、风扇声和房间噪音
- 直播推流（OBS）时给麦克风做实时降噪
- 用命令行脚本批量清理已录制的音频文件
- 没有 RTX 显卡或 Krisp 订阅的电脑上做本地语音降噪

## 场景标签

 · 领域:音频处理/桌面工具

## 证据(README 行号)

> L26: Getsu sits between your microphone and your apps. It removes keyboard and mouse clicks, fan roar, air conditioning,
> L168: * **RNNoise** by Jean-Marc Valin (Xiph.Org, Mozilla): the neural network that suppresses noise. Built from source 
> L181: Microphone > 80 Hz rumble filter > RNNoise (CPU) > noise gate > CABLE Output

## 星数曲线

```mermaid
xychart-beta
    title "skttr87/getsu 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 27 --> 37
    line [28, 29, 30, 31, 33, 36, 35, 36, 36]
```

2026-11-30 28 → 2026-12-29 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cb389b593f39` · [字段定义](../../DATASET.md)*
