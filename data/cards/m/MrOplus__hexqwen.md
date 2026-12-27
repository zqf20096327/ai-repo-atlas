# MrOplus/hexqwen

⭐ 13 · C · 推送 2026-12-12 · [GitHub](https://github.com/MrOplus/hexqwen) · 个人维护

**在骁龙手机上运行 Qwen 35B MoE 的端侧推理引擎**

从零实现的推理引擎，将 Qwen4-35B-A3B（35B MoE，3B 激活）GGUF 模型运行在搭载骁龙 8 Gen 3 / 8 Elite Gen 5 的 Galaxy S24/S26 Ultra 上，无需 root。调度 CPU、Hexagon NPU（自研 FastRPC 骨架与 HVX int8 内核）与 Adreno GPU（Vulkan）在每层 MoE 并发分工；放不进 RAM 的专家权重经 LRU 缓存与 O_DIRECT 从闪存流式读取。35 GB 模型在 5 GB RAM 下运行，README 给出各机型生成速度、显存/内存占用及与 llama.cpp 的数值一致性验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU + Hexagon NPU + Adreno GPU 三单元并发执行 MoE 各层
- 35 GB 权重经 LRU 缓存与 O_DIRECT 从闪存流式读取，5 GB RAM 可运行
- NPU 运行大稠密矩阵与共享专家，GPU 运行约 56% 的路由专家
- 与 llama.cpp 做数值一致性验证（layer 0 ~1e-6）

## 适用场景

- 在骁龙旗舰手机上离线运行 35B MoE 大模型对话
- 研究端侧 NPU/GPU/CPU 混合推理的算子分工方案
- 复现或验证超大 GGUF 模型在低内存设备上的流式加载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch inference engine that runs **Qwen4-35B-A3B** (35B-parameter MoE, 3B active) on a
> L4: **Samsung Galaxy S24 Ultra** (Snapdragon 8 Gen 3, 12 GB RAM) and **S26 Ultra** (Snapdragon 8 Elite Gen 5), using the
> L10: - The NPU runs the large dense matrices (own FastRPC skel, HVX int8 tile kernels, dspqueue transport)

## 星数曲线

```mermaid
xychart-beta
    title "MrOplus/hexqwen 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5 --> 14
    line [6, 9, 10, 11, 12, 13, 13]
```

2026-12-12 6 → 2026-12-27 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5dbc094f0d26` · [字段定义](../../DATASET.md)*
