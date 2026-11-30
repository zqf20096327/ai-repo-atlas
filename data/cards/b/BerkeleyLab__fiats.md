# BerkeleyLab/fiats

⭐ 81 · Fortran · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/BerkeleyLab/fiats) · 组织维护

**面向高性能计算的 Fortran 深度学习库**

用现代 Fortran（2023 标准）实现的神经网络训练与推理库，面向计算科学中的代理模型（surrogate）研究。训练过程通过 `do concurrent` 与多镜像执行暴露并行化机会，并与编译器自动并行化研究联动；支持前馈与残差网络、SGD 与 Adam 优化器、五种激活函数；网络与超参数以 JSON 文件导入导出，可通过 nexport 读取 PyTorch 导出的模型。依赖 fpm 构建，演示应用额外需要 NetCDF/HDF5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 Fortran 2023 `do concurrent` 与 SMPD 并行实现训练与批量推理
- 支持前馈/残差网络、SGD 与 Adam 优化器、Sigmoid/RELU/GELU/Swish/Step 激活函数
- JSON 格式导入导出网络配置与超参数，可经 nexport 转换 PyTorch 模型
- 附带 ICAR 云微物理与 E3SM 气溶胶代理模型的演示应用

## 适用场景

- 在 HPC 环境中训练计算科学任务的神经网络代理模型
- 用 Fortran 代码对已训练网络执行推理
- 探索 Fortran 2023 原生并行特性在深度学习中的表现

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Fiats supports research on the training and deployment of neural-network surrogate models for computational science
> L17: The design of Fiats centers around functional programming patterns that facilitate concurrency, including loop-leve

## 星数曲线

```mermaid
xychart-beta
    title "BerkeleyLab/fiats 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-26", "2026-11-30"]
    y-axis "stars" 77 --> 82
    line [78, 80, 81, 81]
```

2026-10-28 78 → 2026-11-30 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c90b3557084c` · [字段定义](../../DATASET.md)*
