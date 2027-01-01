# open-retina/open-retina

⭐ 28 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/open-retina/open-retina) · [官网](https://open-retina.org) · 组织维护

**面向科研人员的视网膜神经网络建模开源库**

包含跨数据集、跨物种的视网膜神经网络模型的开源仓库，代码改编自 sinzlab/neuralpredictors，配有同名预印本。提供 pip 安装的 openretina 包，支持加载预训练模型执行 forward 推理、在 Jupyter notebook 中训练、通过统一训练脚本以 CLI 配置训练，以及按指引接入新数据集。文档覆盖 CUDA/CPU-only/MPS 等后端配置，社区通过 GitHub 协作贡献，配套 make 命令做格式化、类型检查与单元测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预训练模型（如 hoefling_2024_low_res）的远程加载与 forward 推理
- 支持 pip 安装与源码安装两种方式
- 提供 notebook 与 CLI 配置两条训练路径，并附新数据集接入指引
- 配套预印本 openretina: Collaborative Retina Modelling Across Datasets and Species

## 适用场景

- 下载并运行预训练视网膜模型做前向计算
- 在 Jupyter notebook 中训练自己的视网膜模型
- 将自己的视网膜数据集接入统一训练流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Open-source repository containing neural network models of the retina.
> L40: Test openretina by downloading a model and running a forward pass:
> L46: model = load_core_readout_from_remote("hoefling_2024_low_res", "cpu")

## 星数曲线

```mermaid
xychart-beta
    title "open-retina/open-retina 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 29
    line [27, 26, 27, 28, 28]
```

2026-12-02 27 → 2027-01-01 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `211dd2dc3e67` · [字段定义](../../DATASET.md)*
