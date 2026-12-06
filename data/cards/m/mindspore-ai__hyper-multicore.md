# mindspore-ai/hyper-multicore

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/mindspore-ai/hyper-multicore) · 组织维护 · 中文 README

**面向 Ascend NPU 开发者的 megakernel 编程框架**

HyperMulticore 是运行在华为 Ascend NPU 上的 megakernel 编程框架，将多个计算与通信操作组织进同一次 kernel 执行，在设备侧管理任务依赖、减少独立 kernel 启动，并为计算与通信重叠提供更细粒度调度。开发者可通过计算图或任务组装描述执行过程，也可经 PyTorch 接口接入已有组件。当前提供 MegaMoE（专家并行分发/计算/汇合，支持前向反向）、MegaGate（文本与视觉 token 专家路由）、MegaMHC 及时间线、张量快照诊断工具。运行需 Linux、Ascend NPU、Python ≥3.10 及 CANN 驱动，以 wheel 形式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将计算与通信组织到同一次 kernel，设备侧管理任务依赖
- MegaMoE 支持专家并行的前向与反向计算
- MegaGate 支持文本与视觉 token 的专家路由
- 提供任务时间线与张量快照诊断工具

## 适用场景

- 在 Ascend NPU 上实现 MoE 模型的专家并行计算
- 为已有 PyTorch 模型接入 megakernel 组件
- 排查 kernel 内任务调度与张量取值问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: HyperMulticore 是面向 Ascend NPU 的 megakernel 编程框架，用于将多个计算与通信操作组织到同一次
> L8: 开发者可以通过计算图或任务组装描述执行过程，也可以通过 PyTorch 接口将已有组件接入模型。
> L25: 运行需要 Linux、Ascend NPU、Python ≥3.10，以及配套的 Torch/torch-npu、CANN 和驱动。

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-multicore 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06"]
    y-axis "stars" 9 --> 73
    line [14, 15, 31, 52, 63, 66, 67, 68, 67, 68, 68]
```

2026-11-02 14 → 2026-12-06 68（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9f813aac9bf0` · [字段定义](../../DATASET.md)*
