# stefany-cn/DL_final_project

⭐ 3 · Python · 推送 2026-11-30 · [GitHub](https://github.com/stefany-cn/DL_final_project) · 个人维护

**深度学习课程项目：对比 ResNet-18 四种迁移学习策略**

UFRGS 深度学习课程期末项目，在 Flowers102 与 BloodMNIST 两个数据集上对比 ResNet-18 的四种训练配置（从零训练、线性探测、完整微调、LP-FT），并实现基于相对梯度范数的残差阶段自动选择方法。仓库包含代码、配置、282 次执行的原始结果、统计检验（Wilcoxon/Holm）与图表，提供两级复现路径：版本化结果在 CPU 上几分钟出表，重跑全部实验需 GPU 约 12 小时。训练固定 seeds 并记录 config_hash 与 git_commit 以支持复现核对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种技术对比：scratch、linear probing、完整 fine-tuning、LP-FT
- 基于 ‖∇W‖/‖W‖ 的 4 选 2 残差阶段自动选择（warmup/random_head 两变体）
- 282 次执行结果全部版本化，CPU 几分钟可复现全部表格与图
- seeds 固定、config_hash 记录、Wilcoxon 配对检验与 Holm 校正

## 适用场景

- 复现迁移学习技术的对照实验并核对统计结果
- 在小样本图像分类（花卉/医学影像）上比较微调策略
- 研究基于梯度范数的层选择方法在少量数据下的表现

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: O projeto compara, de forma controlada, quatro configurações de treino de uma ResNet-18
> L17: diferentes quantidades de dados de treino. Além disso, propõe uma **seleção automática** de

## 星数曲线

```mermaid
xychart-beta
    title "stefany-cn/DL_final_project 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `94e0bcccc96d` · [字段定义](../../DATASET.md)*
