# WildPino/SiliconLLM

⭐ 18 · C · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/WildPino/SiliconLLM) · 个人维护

**面向 CPU 的实验性 LLM 架构研究：缓存驻留 SSM 核+稀疏专家库**

一项个人研究项目：围绕 CPU 内存带宽瓶颈设计 LLM 架构，核心为小型状态空间层（Mamba-1 混合核）加 RAM 中的三值权重微型专家库，每 token 读取约 128 个专家；训练采用权重留在系统 RAM、GPU 仅接收三值权重的方式，在普通消费级 PC 上从零训练。README 记录了不同库容量的实验数据（bits per byte、phone-book recall、CPU 吞吐）、核心选择对比与失败实验，明确声明尚不是可用模型，数据仅限 Python 代码，多数结果为单种子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 缓存驻留小型 SSM 核 + RAM 中三值权重专家库的 CPU 原生架构
- 权重驻留系统 RAM、CPU 执行 AdamW 更新的越 VRAM 训练方式
- C 引擎复现 PyTorch logits，1.61B 库在 6 线程约 200 tok/s
- 预注册式实验协议：每项 run 前推送协议，结果以 JSON 存档

## 适用场景

- 研究 CPU 原生 LLM 架构中的稀疏专家库容量与召回关系
- 复现或参考越过 GPU 显存限制的 CPU+GPU 混合训练流程
- 查阅小型模型上的 SSM 核与 attention 对比实验记录

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An LLM architecture built for CPUs: a small core that runs on every token, plus a large memory in system RAM that it
> L14: - a small core (state-space layers plus one sliding-window attention layer) that does the computation on every toke
> L22: testing is whether the combination holds up, and whether it can be trained and run on one consumer machine.

## 星数曲线

```mermaid
xychart-beta
    title "WildPino/SiliconLLM 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2026-12-31 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `99086ad61293` · [字段定义](../../DATASET.md)*
