# NX-AI/xlstm_scaling_laws

⭐ 25 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/NX-AI/xlstm_scaling_laws) · 组织维护

**xLSTM 与 Transformer 神经缩放定律研究的代码与数据集**

ICLR 2026 论文的配套仓库，提供 xLSTM 与密集多头 Transformer 缩放定律研究的全部代码与实验数据：80M–7B 参数模型、2B–2T token 训练数据集的运行日志（pickle 格式）、L(N,D) 参数化拟合脚本、复现论文图表的 Jupyter notebooks 及 FLOP/推理时间分析。另提供 Hugging Face 上的 xLSTM 检查点下载与推理脚本，依赖 mlstm_kernels、xlstm、transformers 包。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供训练运行数据集与参数化 L(N,D) 拟合脚本
- notebooks 复现论文全部图表并含 IsoFLOP 实验设置与 FLOP 计算
- Hugging Face 提供 xLSTM 缩放定律检查点及推理脚本
- 覆盖 80M–7B 参数、2B–2T token 的实验规模

## 适用场景

- 复现 xLSTM 缩放定律论文的图表与分析
- 在自己的实验中访问和可视化训练运行日志数据
- 下载 xLSTM 检查点做长上下文推理测试

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: This repository contains the code and data for our research on xLSTM scaling laws. We investigate the scaling behav
> L72: - `paper_plots/` - Notebooks reproducing all figures from our paper
> L7: >Paper: http://arxiv.org/abs/2510.02228 (Accepted at ICLR 2026)

## 星数曲线

```mermaid
xychart-beta
    title "NX-AI/xlstm_scaling_laws 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-24 24 → 2026-12-23 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88e6f2e14847` · [字段定义](../../DATASET.md)*
