# chabandou/poise-voice-isolator

⭐ 29 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/chabandou/poise-voice-isolator) · [官网](https://chabandou.github.io/poise-voice-isolator/) · 个人维护

**给本机所有声音做实时人声分离、去除背景音乐的桌面应用**

安装在系统音频链路中的应用：截取系统混音（视频、直播、播客等），经神经网络语音模型处理后仅回放人声。提供 DeepFilterNet3（默认）、GTCRN、RNNoise 三种内置模型可切换，静音段跳过推理以降低 CPU 占用，并向音频服务器上报固定延迟以保持音画同步（Linux 端到端 76 ms）。支持 Windows/Linux 桌面应用、TUI 与 headless CLI 三种形态，Android 版本在独立仓库。标注无法保证完全去除音乐。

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

- DeepFilterNet3/GTCRN/RNNoise 三模型内置，TUI 或 --model 切换
- 固定延迟上报给音频服务器保持音画同步（Linux ~76 ms）
- 静音帧跳过模型，笔记本 CPU 推理约 0.12× 实时（GTCRN 约 0.04×）
- 本地运行，无云、无账号、无遥测

## 适用场景

- 观看含背景音乐的视频时只保留人声
- 听播客或直播时抑制音乐与噪声
- 本地全链路处理、不希望音频上云

## 场景标签

 · 领域:音频处理工具

## 证据(README 行号)

> L16:  Real-time voice isolation for everything your computer plays.
> L29: Poise sits between your apps and your speakers. It takes the system mix (YouTube, streams, podcasts), runs it throu
> L31: - **Strips (or massively reduces) music, keeps speech.** DeepFilterNet3 removes instrumentals and background noise 

## 星数曲线

```mermaid
xychart-beta
    title "chabandou/poise-voice-isolator 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-10", "2026-12-15", "2026-12-20"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-21 26 → 2026-12-20 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `773644070810` · [字段定义](../../DATASET.md)*
