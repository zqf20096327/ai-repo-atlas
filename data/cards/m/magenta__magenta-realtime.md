# magenta/magenta-realtime

⭐ 2,287 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/magenta/magenta-realtime) · [官网](https://magenta.withgoogle.com/magenta-realtime-3) · 组织维护

**面向音乐人的开源权重实时音乐生成模型与推理库**

Magenta RealTime 是一组开源权重的实时音乐生成模型（MRT2 由文本、音频提示与 MIDI 引导，MRT3 为输入音轨生成伴奏），项目提供 JAX/MLX 后端的 Python 推理库 magenta-rt、面向 Apple Silicon 的 C++ 流式推理引擎 magentart::core，以及 AUv3 DAW 插件、独立应用等示例。实时流式生成仅支持 Apple Silicon（大模型需 Pro/Max 芯片），任意 Apple Silicon 或 NVIDIA GPU 可离线非实时推理；微调功能尚未提供，v1 已移至 v1_legacy 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开源权重模型 MRT2（230M/2.4B，文本+音频+MIDI 引导）与 MRT3（2.3B，音频伴奏）
- Python 推理库支持 JAX 与 MLX 双后端，另含 C++ 流式推理引擎
- 提供 AUv3 DAW 插件、独立 macOS 应用等预构建示例
- 实时流式生成支持生成速度快于播放的音频

## 适用场景

- 在 MacBook 上用文本与 MIDI 提示实时生成音乐
- 为已有音轨生成 AI 伴奏
- 把模型嵌入 DAW 插件或自建音乐应用

## 场景标签

 · 领域:音频/音乐生成

## 证据(README 行号)

> L8: Magenta RealTime is a family of open-weights models for real-time music generation:
> L14: * A Python library `magenta-rt` for inference with JAX and MLX backends
> L41: **Real-time streaming** requires **Apple Silicon** (M-series). We offer three models so far:

## 星数曲线

```mermaid
xychart-beta
    title "magenta/magenta-realtime 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1843 --> 2326
    line [1883, 1884, 1885, 1887, 1889, 1894, 1896, 1898, 1999, 2138, 2173, 2190, 2219, 2232, 2243, 2257, 2263, 2271, 2274, 2277, 2279, 2282, 2284, 2286, 2286]
```

2026-11-28 1,883 → 2026-12-27 2,286（+403）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `38354f886969` · [字段定义](../../DATASET.md)*
