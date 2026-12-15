# ferdinandobons/pockettitan

⭐ 18 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ferdinandobons/pockettitan) · [官网](https://ferdinandobons.github.io/pockettitan/) · 个人维护

**在 8 GB Apple Silicon Mac 上以流式读取运行 35B 模型的推理引擎**

面向内存仅 8 GB 的 Apple Silicon Mac 的本地推理引擎，基于 MLX 与自研 Metal 内核构建。核心机制是不跳过任何专家：将 Qwen4-35B（MoE，磁盘占用 36.81 GB）的专家权重按需从 SSD 流式读取，高频专家驻留约 1.5 GB 内存缓存，GPU 计算时提前预读，直接在发布的 GSQ 量化文件上计算而不再量化。在 M2 Air 上解码约 5.3 tokens/s，MMLU 79.4%。限制：实验性项目、仅支持 Apple Silicon、prompt 读取较慢，不适合追求快速对话的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专家从 SSD 流式读取，全部路由专家均被计算，不跳过、不再量化
- 自研 Metal 内核直接在发布的 GSQ 量化文件上计算
- M2 Air 8 GB 上生成时内存约 4 GB，MMLU 1,000 题 79.4%
- 提供本地聊天 CLI 与 API 服务器，支持 --offline 离线模式

## 适用场景

- 在 8 GB Mac 上完全离线运行大参数 MoE 模型
- 后台运行的编程 agent 等可等待时间的任务
- 私有文档必须留在本机的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: PocketTitan is an open-source inference engine for Apple Silicon, built with MLX and custom Metal kernels.
> L6: It runs Qwen4-35B-A3B on an 8 GB Mac by streaming experts from the SSD. The model files take up 36.81 GB on disk.
> L71: Standard chat can send searches to Bing and open public HTTPS pages automatically. Local file actions require appro

## 星数曲线

```mermaid
xychart-beta
    title "ferdinandobons/pockettitan 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 19
    line [4, 18]
```

2026-12-14 4 → 2026-12-15 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3cb745863226` · [字段定义](../../DATASET.md)*
