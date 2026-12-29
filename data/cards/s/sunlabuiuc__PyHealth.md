# sunlabuiuc/PyHealth

⭐ 1,740 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sunlabuiuc/PyHealth) · [官网](https://pyhealth.dev) · 组织维护

**面向医疗研究者的临床深度学习工具包：从原始 EHR 到训练评估模型**

基于 PyTorch 的开源医疗 AI 工具包，提供五阶段流水线：数据集加载（MIMIC-III/IV、eICU、OMOP-CDM、EEG、胸片等）、任务定义（死亡率、再入院、住院时长、药物推荐、睡眠分期等）、33+ 模型（RNN/Transformer/RETAIN/SafeDrug 等，一行代码切换）、训练器与评估指标。附医疗编码查询与跨体系映射模块（ICD/CCS/ATC/NDC/RxNorm）及医学代码分词器，各模块可独立使用。数据层用 Polars 流式处理并带磁盘缓存。要求 Python 3.12–3.13。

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

- 支持 MIMIC-III/IV、eICU、OMOP-CDM、EHRShot、睡眠与 EEG 数据集、胸片与临床文本的加载器
- 内置死亡率、再入院、住院时长、药物推荐、医学编码、睡眠分期等现成临床任务
- 33+ 模型统一接口，RNN、Transformer 与 Hugging Face 模型一行切换
- pyhealth.codemap 提供 ICD/CCS/ATC/NDC/RxNorm 的编码查询与跨体系映射，可独立使用

## 适用场景

- 用 MIMIC 数据训练院内死亡率或再入院预测模型
- 做药物推荐、医学编码等临床任务的基准复现
- 在 ICD、ATC、RxNorm 等编码体系间做代码映射
- 用睡眠/EEG 数据集进行睡眠分期建模

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Deep learning for healthcare: from raw EHR data to a trained, evaluated model in about 15 lines.**
> L5: PyHealth is an open-source PyTorch toolkit for building, benchmarking and reproducing clinical AI models. It works w
> L52: - **33+ models, one interface.** RNN, Transformer and Hugging Face models through RETAIN, SafeDrug, GAMENet, StageN

## 星数曲线

```mermaid
xychart-beta
    title "sunlabuiuc/PyHealth 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1710 --> 1742
    line [1712, 1713, 1716, 1717, 1719, 1720, 1721, 1723, 1724, 1725, 1728, 1729, 1730, 1733, 1734, 1736, 1738, 1739, 1740, 1740]
```

2026-11-30 1,712 → 2026-12-29 1,740（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `55b15c19c76b` · [字段定义](../../DATASET.md)*
