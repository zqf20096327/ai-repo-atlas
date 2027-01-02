# ryoooo/gt2midi

⭐ 13 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ryoooo/gt2midi) · 个人维护

**给电吉他用户的实时转 MIDI 插件，含复音检测**

用 Rust 编写的实时吉他转 MIDI 的 CLAP 音频插件：标准电吉他接音频接口的单声道干净信号即可驱动软件乐器，无需特殊拾音器或虚拟 MIDI 驱动。单音跟踪默认用轻量 DSP 实现；复音跟踪（实验性）使用 CNN-GRU 神经网络同时检测最多六个音高，模型权重单独提供，推理在本地 CPU 上运行，不需要 GPU、Python 或网络连接。插件将拨弦力度映射为 MIDI velocity，提供门限、音高范围、velocity 曲线等可调参数。仅在 Windows x64、REAPER 7 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CNN-GRU 神经网络复音检测（实验性，最多同时六音）
- CPU 本地推理，无需 GPU、Python 或网络连接
- 拨弦力度转 MIDI velocity，含曲线/增益/上下限调节
- 预编译 Windows x64 二进制，支持从源码构建

## 适用场景

- 用电吉他直接演奏 DAW 里的软件乐器
- 实时把吉他录音转成 MIDI 音符轨道
- 在 REAPER 中加载 CLAP 插件做实时音高跟踪

## 场景标签

 · 领域:音频/音乐信息检索

## 证据(README 行号)

> L5: **gt2midi is a real-time guitar-to-MIDI CLAP plugin written in Rust, with deep learning for polyphonic pitch detecti
> L11: - **Polyphonic tracking (experimental)** — A CNN-GRU neural network detects up to six distinct pitches at once. Mod
> L13: - **Offline playback** — Inference runs locally on your CPU. No GPU, Python or internet connection is required to p

## 星数曲线

```mermaid
xychart-beta
    title "ryoooo/gt2midi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-12-31 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `aa6368c6b11e` · [字段定义](../../DATASET.md)*
