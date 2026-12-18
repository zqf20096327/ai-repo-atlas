# mindspore-ai/hyper-multicore

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/mindspore-ai/hyper-multicore) · 组织维护 · 中文 README

**面向 Ascend NPU 的 megakernel 编程框架，聚焦 MoE**

HyperMulticore 是华为维护的面向 Ascend NPU 的 megakernel 编程框架：将多个计算与通信操作组织到同一次 kernel 执行中，在设备侧管理任务依赖、减少独立 kernel 启动，并为计算与通信重叠提供细粒度调度。开发者通过计算图或任务组装描述执行过程，也可经 PyTorch 接口接入已有组件。当前提供 MegaMoE（专家并行分发/计算/汇合）、MegaGate（专家路由）、MegaMHC（残差流混合归一化）及时间线/张量快照诊断工具。运行需 Linux、Ascend NPU、Python ≥3.10、torch-npu、CANN 与驱动，采用 wheel 安装，Apache 2.0 许可。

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

- MegaMoE 专家并行分发、计算与汇合，支持前向与反向
- MegaGate 支持文本与视觉 token 的专家路由
- 设备侧任务依赖管理与计算通信重叠调度
- 任务时间线与张量快照诊断工具

## 适用场景

- 在 Ascend NPU 上构建融合计算与通信的 MoE 模型
- 通过 PyTorch 接口将已有模型组件接入 megakernel 执行
- 诊断分析 kernel 内部任务时间线与张量值

## 场景标签

 · 领域:AI 基础设施/异构计算框架

## 证据(README 行号)

> L5: HyperMulticore 是面向 Ascend NPU 的 megakernel 编程框架，用于将多个计算与通信操作组织到同一次
> L6: kernel 执行中。框架在设备侧管理任务依赖，减少独立 kernel 启动，并为计算与通信重叠提供更细粒度的调度。
> L8: 开发者可以通过计算图或任务组装描述执行过程，也可以通过 PyTorch 接口将已有组件接入模型。

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-multicore 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 67, 68, 69, 70, 70]
```

2026-11-19 66 → 2026-12-18 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e19dc0acd861` · [字段定义](../../DATASET.md)*
