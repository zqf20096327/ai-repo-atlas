# bigd4/PyNEP

⭐ 71 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bigd4/PyNEP) · 个人维护

**GPUMD 机器学习势 NEP 的 Python 接口，供材料计算使用**

PyNEP 为 GPUMD 中的机器学习势 NEP 提供 Python 接口：提供 ASE calculator 计算能量/力/应力，支持原子描述符与 latent descriptor 计算、参数梯度投影、phonopy 声子计算（需 phonopy 与 spglib）及最远点采样结构筛选。默认 CPU 构建（C++11 编译、pybind11），可选 CUDA 12 后端（CuPy，Python 3.10+）加速全周期性小结构的批量描述符计算；CUDA 路径不支持 NEP5 与非周期晶胞。面向使用机器学习势做原子模拟的科研用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASE calculator 形式调用 NEP 计算能量/力/应力
- 原子描述符、latent descriptor 与参数梯度计算
- 可选 CUDA 12 后端（CuPy）加速批量描述符计算
- GPUMD 训练数据与 ASE Extended XYZ 格式互转

## 适用场景

- 为原子构型批量计算 NEP 描述符用于训练数据构建
- 在 ASE 工作流中以 NEP 势做单点能/力计算
- 基于 NEP 做声子（phonopy）计算
- 从 GPUMD 旧格式训练文件迁移到 Extended XYZ

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: **PyNEP** is a python interface of the machine learning potential **NEP** used in **GPUMD**.
> L7: - ase calculator of NEP

## 星数曲线

```mermaid
xychart-beta
    title "bigd4/PyNEP 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-12-23"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-10-18 71 → 2026-12-23 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `18fed36c1c2d` · [字段定义](../../DATASET.md)*
