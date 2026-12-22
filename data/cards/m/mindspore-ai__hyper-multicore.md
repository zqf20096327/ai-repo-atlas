# mindspore-ai/hyper-multicore

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mindspore-ai/hyper-multicore) · 组织维护 · 中文 README

**面向 Ascend NPU 的 megakernel 编程框架，供模型开发者使用**

HyperMulticore 是华为 Ascend NPU 上的 megakernel 开发框架，将多个计算与通信操作组织到同一次 kernel 执行中：设备侧管理任务依赖、减少独立 kernel 启动、提供计算与通信重叠的细粒度调度。开发者通过计算图或任务组装描述执行过程，也可经 PyTorch 接口接入已有组件。当前组件含 MegaMoE（专家并行前向/反向）、MegaGate（文本与视觉 token 专家路由）、MegaMHC（四路残差流混合归一化）及时间线、张量快照诊断工具。运行要求 Linux、Ascend NPU、Python ≥3.10 与 Torch/torch-npu、CANN 及驱动，Apache 2.0 许可。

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

- MegaMoE 支持专家并行的分发、计算、汇合的前向与反向
- 设备侧任务依赖管理与计算通信重叠调度
- PyTorch 接口接入已有模型组件
- 任务时间线与张量快照诊断工具

## 适用场景

- 在 Ascend NPU 上开发 MoE 模型的 megakernel 实现
- 将已有 PyTorch 组件接入融合的 kernel 执行流程
- 采集任务时间线与张量快照排查性能与精度问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: HyperMulticore 是面向 Ascend NPU 的 megakernel 编程框架，用于将多个计算与通信操作组织到同一次
> L8: 开发者可以通过计算图或任务组装描述执行过程，也可以通过 PyTorch 接口将已有组件接入模型。

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-multicore 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-22"]
    y-axis "stars" 66 --> 71
    line [67, 68, 67, 68, 69, 70, 70]
```

2026-11-23 67 → 2026-12-22 70（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `75df9ff72c4d` · [字段定义](../../DATASET.md)*
