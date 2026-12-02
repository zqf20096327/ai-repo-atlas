# simoneiacomino/xenolith

⭐ 43 · C · MIT · 推送 2026-11-20 · [GitHub](https://github.com/simoneiacomino/xenolith) · 个人维护

**面向 Intel 集成显卡的纯 C 本地 LLM 推理引擎**

Xenolith 是运行于 Linux 的纯 C 推理引擎，针对 Intel Xe 架构集成显卡与 Gemma 4 26B-A4B QAT 模型，面向单机单用户本地推理场景。核心机制是按计算阶段分离设备：prefill 阶段在 GPU 上并行执行，decode 阶段交给 CPU，以利用共享内存带宽。通过 GPU device ID 管理兼容性，区分已测试与未测试设备；不内置 agent，而是提供有状态的会话协议供外部 harness 接入，需 fork 或编写适配器。源码构建，目前不支持独显。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- prefill 用 GPU、decode 用 CPU 的分阶段推理设计
- 通过 Level Zero / intel-compute-runtime 支持 Xe 系集成显卡，按 device ID 启用
- 有状态会话协议，可向 harness 暴露 prefill 进度等信息
- 提供 Xenopi 适配器与 CodeXe fork 作为接入示例

## 适用场景

- 在带 Intel 集成显卡的笔记本上本地运行 Gemma 4 26B-A4B QAT
- 为本地 agent harness 接入一个单机推理后端
- 在 CPU/GPU 共享内存的低带宽设备上做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Xenolith is a pure C inference engine for Intel integrated GPUs on Linux, currently focused on Gemma 4 26B-A4B QAT.
> L94: So now we need a way to connect your harness to Xenolith. The standard way is a stateless chat/completions HTTP ser
> L95: I thought that, in this context, it would be better to create a stateful protocol so that the harness could talk to

## 星数曲线

```mermaid
xychart-beta
    title "simoneiacomino/xenolith 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-30", "2026-12-02"]
    y-axis "stars" 33 --> 44
    line [34, 35, 36, 37, 38, 40, 41, 43, 43]
```

2026-10-30 34 → 2026-12-02 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7ae80c2b560f` · [字段定义](../../DATASET.md)*
