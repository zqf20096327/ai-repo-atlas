# chenxingqiang/alphafold-notebooks

⭐ 31 · Python · 推送 2026-12-08 · [GitHub](https://github.com/chenxingqiang/alphafold-notebooks) · 个人维护 · 中文 README

**面向蛋白质下游任务微调 AlphaFold/Boltz 的框架与算法笔记本集**

围绕共享的 finetuning/ 框架构建：加载官方 AlphaFold 3 公开权重（405 个张量校验），冻结主干后通过 LoRA/Adapter/Head-only/Full 四种策略训练任务头，仅导出 adapter 文件以避免再分发基础权重；支持 AF2/AF3（JAX/Haiku）与 Boltz-1/2（PyTorch）四类主干，覆盖结合亲和力、虚拟筛选、稳定性、抗体设计等 50+ 下游任务。另附 85 个覆盖各模型算法细节的 Jupyter 笔记本与论文索引。结构训练部分为设计契约，不含多卡训练实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AF3 权重加载/校验/下载 CLI 与 LoRA 微调，仅导出 adapter-only 文件
- 四种微调策略（LoRA/Adapter/Head-only/Full）与 50+ 下游任务注册表
- AF2 32 个、AF3 23 个、Boltz 30 个算法笔记本，含 NumPy 实现与测试
- 结构训练遵循 Protenix 契约，限定公开初始化权重

## 适用场景

- 在自有蛋白质数据上为药物发现任务训练结合亲和力/ADMET 预测头
- 通过算法笔记本逐步学习 AlphaFold2/3 与 Boltz 的内部机制
- 小数据场景下用 LoRA 适配 AF3 做突变效应或稳定性预测

## 场景标签

`微调` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Fine-tune **AlphaFold 3**, **AlphaFold 2**, **Boltz-1**, and **Boltz-2** on downstream protein tasks. Algorithm note
> L19: This repo is built around a shared `finetuning/` framework. Official AlphaFold 3 **v3.0.4** weights are now a publi
> L40: 3. Freeze the backbone, train LoRA + a task head (`AlphaFold3FineTuner`).

## 星数曲线

```mermaid
xychart-beta
    title "chenxingqiang/alphafold-notebooks 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-21"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-22 30 → 2026-12-21 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c8b14bcb72f` · [字段定义](../../DATASET.md)*
