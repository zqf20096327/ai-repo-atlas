# 42Ar/jaxon

⭐ 16 · Python · GPL-3.0 · 推送 2026-11-03 · [GitHub](https://github.com/42Ar/jaxon) · 个人维护

**面向 JAX/NumPy 用户的 pytree 到 HDF5 序列化库**

Python 库，提供 save/load 两个 API，把任意嵌套的 pytree（dict/list/dataclass/NamedTuple/NumPy 数组/JAX Array 等）写入 HDF5 文件并在读取时还原原始 Python 类型与对象引用身份。存储格式自描述，可用 h5dump、HDFView 等标准工具检查。针对 dataclass 结构变化提供 schema evolution 选项，支持自定义类型 marshaler、可选的 dill 序列化兜底，以及按路径过滤的部分加载。要求 Python ≥ 3.10，通过 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- save/load API 将 pytree 存为自描述 HDF5 文件，可脱离原代码读取
- 跨 save/load 保留对象引用身份与精确 Python 数值类型
- dataclass 字段增删时的 schema evolution 加载选项
- load_filter 按路径部分加载大型 pytree

## 适用场景

- 保存和恢复 JAX/Equinox 训练中的模型参数 pytree
- 将含 NumPy 数组与 dataclass 的科学计算结果存档为可长期检查的 HDF5
- 大文件中只加载所需子树，跳过无关分支

## 场景标签

 · 领域:机器学习/科学计算工具

## 证据(README 行号)

> L14: Jaxon is well suited for machine learning and scientific computing. It is especially
> L16: JAX, such as Equinox.
> L25: pip install jaxon

## 星数曲线

```mermaid
xychart-beta
    title "42Ar/jaxon 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `33c29d47a1d6` · [字段定义](../../DATASET.md)*
