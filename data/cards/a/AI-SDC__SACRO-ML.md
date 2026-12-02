# AI-SDC/SACRO-ML

⭐ 45 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/AI-SDC/SACRO-ML) · [官网](https://ai-sdc.github.io/SACRO-ML/) · 组织维护

**对已训练 ML 模型做统计披露控制评估的工具包**

面向训练完成的机器学习模型，提供统计披露控制（SDC）管理工具：safemodel 包在训练前评估超参数、数据集与架构组合的理论披露风险，并在可用时采用差分隐私优化器；attacks 包在训练后通过成员推断攻击（LiRA、QMIA）、属性推断及结构化攻击评估实际披露风险，输出人类可读报告。支持 scikit-learn 与 PyTorch 的分类/回归模型，部分攻击仅需模型预测概率的 CSV 文件即可运行。由 DARE UK 等英国科研项目支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- safemodel 训练前评估理论披露风险并遵循差分隐私最佳实践
- attacks 提供统一 API 的攻击套件（LiRA、QMIA、属性推断、结构攻击）
- 结构攻击提供低成本指标，可在昂贵 MIA 之前指示披露性
- 支持 scikit-learn/PyTorch 模型，部分攻击可仅凭预测概率 CSV 运行

## 适用场景

- 在贵重模型训练前评估配置的披露风险以节省资源
- 对已训练分类模型运行成员推断等模拟攻击评估披露风险
- 生成模型披露风险的报告供数据环境审批参考

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L12: The `sacroml` package is a collection of tools and resources for managing the statistical disclosure control (SDC) 
> L15: * An **attacks** package that provides *post-hoc* SDC by assessing the empirical disclosure risk of a classificatio
> L18: Classification and regression models from scikit-learn and PyTorch are broadly supported within the package. Some a

## 星数曲线

```mermaid
xychart-beta
    title "AI-SDC/SACRO-ML 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-18", "2026-12-02"]
    y-axis "stars" 41 --> 46
    line [43, 44, 42, 44, 45, 45]
```

2026-10-30 43 → 2026-12-02 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d59bef82cea4` · [字段定义](../../DATASET.md)*
