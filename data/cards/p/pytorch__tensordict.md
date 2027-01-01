# pytorch/tensordict

⭐ 1,051 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pytorch/tensordict) · [官网](https://docs.pytorch.org/tensordict) · 组织维护

**PyTorch 张量组容器：把一组张量当作一个张量操作**

TensorDict 提供一个类似 dict 的容器，持有共享批大小的多个张量，使索引、重塑、堆叠、.to(device)、保存等操作一次性作用于整组；兼容 torch.compile、torch.func 与 torch.export。TensorClass 提供类型化、可编译的批量 dataclass。纯 Python 实现，依赖 PyTorch、NumPy、cloudpickle，要求 Python 3.10+ 与 PyTorch 2.11+，由 PyTorch 组织维护，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 张量组共享批大小，索引/重塑/堆叠/设备迁移一次作用于全部
- 兼容 torch.compile、torch.func（vmap、grad）与 torch.export
- 支持磁盘持久化数据集并按样本读取，导出 numpy/pandas/h5/zarr
- 自 0.15 起无编译代码，发布不再绑定 PyTorch 版本

## 适用场景

- 组织训练批次、粒子系统或图批次等张量组并统一操作
- 强化学习或 LLM 后训练流水线中管理结构化张量数据
- 将数据集保存到磁盘后按需读取单个样本
- 用 vmap 批量运行模型集成

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L1: # TensorDict
> L3: **A `dict[str, torch.Tensor]` that behaves like one tensor.**
> L60: pip install tensordict

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/tensordict 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 1043 --> 1053
    line [1044, 1046, 1047, 1048, 1049, 1051, 1052, 1051, 1051]
```

2026-12-02 1,044 → 2027-01-01 1,051（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e92e9df2b057` · [字段定义](../../DATASET.md)*
