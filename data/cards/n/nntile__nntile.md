# nntile/nntile

⭐ 59 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nntile/nntile) · 组织维护

**面向大模型训练的分布式任务并行训练框架**

NNTile 是一个任务并行范式的神经网络训练框架，通过任务在可用硬件资源间动态分配计算并异步搬运数据。2.0 版本基于 NNHaul 运行时运行在单 GPU CUDA 上，内核支持分块寻址存储以限制激活显存占用；同一源码可构建无 GPU 的模拟 wheel，按成本画像回放工作负载。提供 torch_nntile 的 pip wheel 与 CMake 源码构建，由 Skoltech 与 AIRI 的研究者开发，CUDA 12.x 与 compute capability 7.0+ 是上设备的运行条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务并行范式：动态分配计算、异步搬运数据
- 单个 CUDA 设备上训练/微调 transformer 语言模型，分块 tile 存储限制激活显存
- 通过 torch_nntile.nn 在 device=nntile 上运行 PyTorch autograd 模型（PrivateUse1 dispatcher）
- 同源构建模拟 wheel（+sim），无 GPU 时按成本画像回放工作负载

## 适用场景

- 在单张 CUDA GPU 上训练或微调 transformer 语言模型
- 把现有 PyTorch autograd 模型经 torch_nntile 接口迁移到 nntile 设备运行
- 无 GPU 机器上先用模拟 wheel 回放训练负载评估成本

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7: **NNTile** is a framework for training large neural networks. It relies on a
> L66: 1. Training and fine-tuning transformer language models on a single CUDA
> L93: CUDA 12.x and compute capability **7.0+** are required to run on a device

## 星数曲线

```mermaid
xychart-beta
    title "nntile/nntile 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-24", "2026-12-25"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-11-26 57 → 2026-12-25 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `207b23706d47` · [字段定义](../../DATASET.md)*
