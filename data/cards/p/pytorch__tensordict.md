# pytorch/tensordict

⭐ 1,049 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pytorch/tensordict) · [官网](https://docs.pytorch.org/tensordict) · 组织维护

**PyTorch 张量组容器库：像单张量一样批量操作多张量**

面向 PyTorch 开发者的数据容器库：TensorDict 将共享批维度的多张量（如图像/标签/嵌套文本）作为单一对象索引、重塑、堆叠与迁移设备；TensorClass 提供类型化、可批处理且兼容 torch.compile 的 dataclass。支持磁盘存储与按样本读取、命名条目模型接口、torch.vmap 模型集成、导出 numpy/pandas/h5/zarr。纯 Python，依赖 PyTorch 与 NumPy，API 尚处 pre-1.0 阶段。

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

- 多张量共享批维度，索引/堆叠/.to(device) 一次作用于全体
- 兼容 torch.compile、torch.func（vmap/grad）与 torch.export
- 支持数据集落盘后按样本读取，及 numpy/pandas/h5/zarr 导出
- 被 TorchRL、verl、MuJoCo Playground 等项目使用

## 适用场景

- 强化学习训练批的统一存储与操作
- 按样本读取大规模数据集而无需整体加载
- 用命名条目构建读写张量的模型模块

## 场景标签

 · 领域:深度学习工具/数据结构库

## 证据(README 行号)

> L3: **A `dict[str, torch.Tensor]` that behaves like one tensor.**
> L128: |Does it work with `torch.compile`?|Yes, and with `torch.func` (`vmap`, `grad`) and `torch.export`, because Tensor

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/tensordict 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 1043 --> 1050
    line [1046, 1044, 1046, 1047, 1048, 1049, 1049]
```

2026-11-25 1,046 → 2026-12-24 1,049（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d7e6c5c03b0` · [字段定义](../../DATASET.md)*
