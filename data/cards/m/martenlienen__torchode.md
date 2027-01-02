# martenlienen/torchode

⭐ 290 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/martenlienen/torchode) · [官网](https://torchode.readthedocs.io) · 个人维护

**面向 PyTorch 的批量并行 ODE 求解器库**

torchode 提供一组单步 ODE 求解器（如 dopri5、tsit5），兼容 torch.compile，并在 batch 维度上并行执行：每个样本可采用各自的步长，避免变刚度模型中的性能陷阱，且预测不依赖 batch 组成。以 pip 包发布，附文档与示例代码，来自一篇有引用条目的论文工作。README 未说明硬件要求，安装仅需 pip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 dopri5、tsit5 等单步 ODE 求解器
- 兼容 torch.compile，编译后可获得性能提升
- batch 内逐样本自适应步长，各样本独立求解
- 提供论文引用条目与文档

## 适用场景

- 在 PyTorch 中训练带 Neural ODE 组件的模型
- 对 batch 内难度差异大的样本做并行 ODE 积分
- 需要与 torch.compile 配合的 ODE 求解场景

## 场景标签

 · 领域:深度学习/科学计算

## 证据(README 行号)

> L5: torchode is a suite of single-step ODE solvers such as `dopri5` or `tsit5` that are
> L6: compatible with PyTorch's JIT compiler `torch.compile` and parallelized across a batch.
> L50: @inproceedings{lienen2022torchode,

## 星数曲线

```mermaid
xychart-beta
    title "martenlienen/torchode 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 289 --> 291
    line [290, 290]
```

2026-12-03 290 → 2027-01-02 290（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1143b5abb8a3` · [字段定义](../../DATASET.md)*
