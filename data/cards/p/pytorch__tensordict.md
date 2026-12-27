# pytorch/tensordict

⭐ 1,052 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pytorch/tensordict) · [官网](https://docs.pytorch.org/tensordict) · 组织维护

**为 PyTorch 开发者提供的批量张量容器与类型化数据类**

TensorDict 将一组共享 batch 维度的张量（如训练批次、粒子系统、图数据）作为一个对象持有，索引、reshape、stack、.to(device)、保存等操作一次性作用于全部条目，并兼容 torch.compile；TensorClass 提供类型化、可编译的批量 dataclass。纯 Python 实现，依赖 PyTorch、NumPy、cloudpickle 等，被物理、气象、机器人、强化学习（TorchRL）与 LLM 后训练（verl）等领域使用，由 PyTorch 组织维护，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享 batch 维度的一组张量可整体索引/reshape/stack/搬运设备
- 兼容 torch.compile、torch.func（vmap/grad）与 torch.export（pytree 实现）
- TensorClass：类型化 dataclass，方法可在单条目或任意批次形状上运行
- 支持 to_dict/numpy/pandas/h5/zarr 导出与数据集落盘按样本读取

## 适用场景

- 管理强化学习或 LLM 后训练中的训练批次数据
- 处理物理、气象、基因组等成组张量数据结构
- 为带命名条目的模型构建输入输出容器
- 无 padding 地堆叠不同长度的样本

## 场景标签

 · 领域:深度学习基础库/数据结构

## 证据(README 行号)

> L9: PyTorch code that handles groups of tensors, such as a training batch, a
> L44: ProtoMotions), reinforcement learning
> L45: (TorchRL), and LLM post-training

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/tensordict 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1043 --> 1053
    line [1046, 1044, 1046, 1047, 1048, 1049, 1051, 1052]
```

2026-11-28 1,046 → 2026-12-27 1,052（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3921b978136a` · [字段定义](../../DATASET.md)*
