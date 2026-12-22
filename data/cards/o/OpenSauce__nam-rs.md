# OpenSauce/nam-rs

⭐ 21 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OpenSauce/nam-rs) · [官网](https://docs.rs/nam-rs) · 个人维护

**Neural Amp Modeler .nam 模型的纯 Rust 实时推理库**

面向音频线程的 NAM 神经放大器模型推理库，供加载 .nam 捕获文件并逐块处理音频，适配 JACK 回调与 VST3/CLAP process() 等实时音频图。纯 Rust 实现，仅三个依赖，处理过程零分配、不加锁、无系统调用，并有测试强制保证实时安全；输出与 Python/C++ 参考实现校验对齐。支持 WaveNet、LSTM、A2（含可调 CPU 占用的 slimmable 模型）等架构，尚不支持 ConvNet 与多通道输入。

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

- 处理过程零分配、无锁、无系统调用，测试强制实时安全
- 与 NAM Core 输出校验：109 个捕获误差低于 −129 dBFS RMS
- 覆盖 WaveNet/LSTM/A2 架构，含可切换子模型的 SlimmableContainer
- 自动选择最快 CPU 代码路径，无需编译标志

## 适用场景

- 在吉他音箱/踏板模拟插件中加载 .nam 模型做实时推理
- 在 JACK 或 VST3/CLAP 音频宿主的音频线程中运行神经放大器模型
- 用 Rust 构建需要零分配实时 DSP 的信号链

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Pure-Rust, real-time-safe inference for Neural Amp Modeler (NAM) `.nam` models.
> L12: `nam-rs` is built for the audio thread: a JACK callback, a VST3/CLAP `process()`, or any

## 星数曲线

```mermaid
xychart-beta
    title "OpenSauce/nam-rs 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 20, 19, 20, 21, 21]
```

2026-11-23 15 → 2026-12-22 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f7649c847f86` · [字段定义](../../DATASET.md)*
