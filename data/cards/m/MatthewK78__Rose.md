# MatthewK78/Rose

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/MatthewK78/Rose) · 个人维护

**面向 PyTorch 训练的无状态切片范围均衡优化器**

Rose（Range-Of-Slice Equilibration）是 v2.0.0 的 PyTorch 优化器库，通过范围归一化的梯度更新实现无状态优化：不维护动量或二阶矩缓冲，内存开销接近标准 SGD。机制包括零包含切片范围归一化、梯度中心化、仅向上稳定化、单元素切片的 signSGD 回退、切片数补偿、解耦指数权重衰减与 BF16 随机舍入。经 PyPI 发布，要求 Python ≥ 3.10、PyTorch ≥ 2.0，作者建议训练时禁用梯度裁剪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无状态更新：无动量缓冲与运行方差估计，内存接近标准 SGD
- 逐切片零包含范围归一化，更新幅度由有效步长约束
- 单元素切片 signSGD 回退与切片数步长补偿
- BF16 随机舍入（每张量单次随机采样）与解耦权重衰减

## 适用场景

- 为 PyTorch 训练替换现有自适应优化器
- 在显存受限场景减少优化器状态开销
- 对扩散模型、GPT/LLM 等进行训练或微调（含 LoRA）

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  PyTorch Optimizer
> L7: Stateless optimization through range-normalized gradient updates.
> L59: pip install rose-opt

## 星数曲线

```mermaid
xychart-beta
    title "MatthewK78/Rose 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-05", "2026-12-09"]
    y-axis "stars" 78 --> 81
    line [79, 80, 80]
```

2026-11-10 79 → 2026-12-09 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f8478c242364` · [字段定义](../../DATASET.md)*
