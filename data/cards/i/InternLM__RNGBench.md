# InternLM/RNGBench

⭐ 42 · Python · 推送 2026-10-26 · [GitHub](https://github.com/InternLM/RNGBench) · [官网](https://internlm.github.io/RNGBench/) · 组织维护 · 中文 README

**面向研究者的多模态大模型 Non-Markov 游戏评测基准**

EMNLP 2026 论文 RNGBench 的官方实现：通过 Matching Pairs 与 3D Maze 两个游戏，在闭环中以受控难度隔离模型的 remember-to-act 能力，评测对象为多模态大语言模型。仓库提供统一评测框架（共享模型注册表与 harness、严格解析器）、单人与 Duel 对战协议、难度与模态可配置的 sweep 启动器。模型通过 OpenAI 兼容端点或原生 API 接入，训练实验所用数据生成引擎未包含在本发布中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个互补游戏：静态卡片记忆（Matching Pairs）与动态空间记忆（3D Maze）
- 闭环 remember-to-act 评测：错误回忆改变后续观测
- Duel 对战协议与最长约 128K token、约 350 张图的长上下文压力配置
- 共享模型注册表与统一解析器，模型预设跨两个游戏生效

## 适用场景

- 评测多模态大模型在隐藏状态需从历史重建的任务上的表现
- 对自有模型跑 Matching Pairs / 3D Maze 并生成逐局轨迹数据
- 搭建两个模型在同一棋盘上的对战评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L43: changes what it sees next. **RNG-Bench** isolates this **remember-to-act** ability
> L53: Both run under one harness and one strict parser, so a score drop reflects
> L164: Both games share one model registry (`model_presets.py`) and one eval harness

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/RNGBench 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-07 42 → 2026-12-07 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2b555bb5ecf6` · [字段定义](../../DATASET.md)*
