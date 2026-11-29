# Synthefy/synthefy-nori

⭐ 80 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/Synthefy/synthefy-nori) · [官网](https://docs.synthefy.com/nori/) · 组织维护

**面向表格回归的基础模型：免训练上下文学习预测并给出分布**

Nori 是一个表格数据回归基础模型，通过 in-context learning 在单次前向传播中对新查询行做出预测，无需任务特定训练或微调；训练数据全部为合成数据。仓库提供训练、推理、评测工具及 Hugging Face 权重（nori-6m/1-5/30m/100m 四个尺寸），以 scikit-learn 风格的 NoriRegressor 接口使用，支持本地、remote 托管与 SageMaker 三种执行模式，默认检查点带 999 分位数 pinball 头输出预测分布。remote 托管模式需 API key。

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

- fit 仅存储上下文行、predict 单次前向输出，无训练循环与超参数
- 999 分位数 pinball 头支持 quantiles/full 预测分布输出
- 接受原始 pandas DataFrame，自动编码数值/类别/自由文本列
- 权重托管于 Hugging Face Hub 四个尺寸仓库，首次调用自动下载缓存

## 适用场景

- 对小样本表格回归任务直接获得带预测区间的结果
- 不写训练代码、把模型当 scikit-learn 估计器做回归
- 通过 remote/SageMaker 模式调用托管推理
- 需要 CRPS/区间评分等校准与不确定性量化评估

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L11: Nori is a tabular foundation model for **regression**
> L12: via in-context learning (ICL). Given a few labeled rows as context, it predicts on
> L13: new query rows in a single forward pass, with no task-specific training or fine-tuning.

## 星数曲线

```mermaid
xychart-beta
    title "Synthefy/synthefy-nori 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-29"]
    y-axis "stars" 75 --> 81
    line [76, 77, 76, 77, 78, 80, 80]
```

2026-10-27 76 → 2026-11-29 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dcd16b10de97` · [字段定义](../../DATASET.md)*
