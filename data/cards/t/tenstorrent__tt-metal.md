# tenstorrent/tt-metal

⭐ 198 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tenstorrent/tt-metal) · [官网](https://docs.tenstorrent.com/tt-metal/latest/ttnn/) · 组织维护

**Tenstorrent 硬件上的神经网络算子库与内核编程模型**

tt-metal 包含两部分：TT-NN 是 Python/C++ 神经网络算子库，提供针对 Llama、Qwen、Mixtral、Whisper 等模型的演示与性能指标（TTFT、吞吐、TP/DP 并行度）；TT-Metalium 是面向 Tenstorrent 硬件的低层内核编程模型，附带计算/数据搬运内核示例（Hello World、Matmul、Eltwise、分片等）。还提供可视化器、调试器、系统管理接口、Tracy Profiler、Watcher 等工具链，以及 Scale-Out/Scale-Up 多设备编程技术报告，面向在 Tenstorrent Wormhole/Blackhole 设备上开发与优化模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TT-NN 神经网络算子库（Python & C++）与模型性能指标表
- TT-Metalium 低层内核编程模型与官方编程示例集
- TT-NN Visualizer、TT-Exalens、TT-SMI、Tracy、Watcher 等调试与分析工具
- 附 Apache 2.0 许可与 bounty 计划

## 适用场景

- 在 Tenstorrent Wormhole/Blackboard 硬件上运行 LLM 与语音模型
- 为 Tenstorrent 设备编写和调试自定义内核
- 多设备 mesh 的 Scale-Up/Scale-Out 编程

## 场景标签

`图像生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L8: **TT-NN** is a Python & C++ Neural Network OP library.
> L83: **TT-Metalium** is our low-level programming model, enabling kernel development for Tenstorrent hardware.
> L54: Blackhole software optimization is under active development. Please join us in shaping the future of open source AI

## 星数曲线

```mermaid
xychart-beta
    title "tenstorrent/tt-metal 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 151 --> 202
    line [155, 157, 161, 163, 164, 167, 175, 176, 178, 179, 180, 181, 182, 183, 185, 188, 189, 191, 192, 193, 194, 197, 198, 198]
```

2026-12-03 155 → 2027-01-01 198（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `30e4ce24ba56` · [字段定义](../../DATASET.md)*
