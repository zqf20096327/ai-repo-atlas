# upgini/upgini

⭐ 360 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/upgini/upgini) · [官网](https://upgini.com) · 组织维护

**为 ML 管线从外部数据源检索并生成相关特征的 Python 库**

Python 库形态的数据搜索与特征增强引擎：以标注训练集为输入，用日期、邮箱、电话、邮编、IP 等搜索键匹配数百个公共/社区/付费外部数据源，自动筛选能提升模型精度的特征并计算精度提升指标；底层用 LLM 数据增强、GNN、RNN 生成特征并在多源间做集成。提供 Scikit-learn 兼容接口与拖拽搜索 UI，支持二分类/多分类/回归/时序预测。数据源访问需注册获取 API key，部分数据源为商业来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用搜索键自动匹配并检索外部数据源，过滤仅与目标相关而不提升精度的特征
- LLM 数据增强、GNN、RNN 自动特征生成与多源集成
- 计算特征增强后的精度指标与 uplift，并做 out-of-time 稳定性检验
- Scikit-learn 兼容接口，支持 6 类搜索键（date/phone/邮编/email/国家/IP）

## 适用场景

- 为 Kaggle 竞赛方案补充外部特征以提升榜单成绩
- 零售销售预测等多变量时序任务引入外部数据特征
- AutoML 流程外挂低代码特征工程（搭配 PyCaret 等教程）
- 信用违约预测等表格监督学习任务的假设检验加速

## 场景标签

 · 领域:机器学习/数据科学工具

## 证据(README 行号)

> L19: **Upgini** is an intelligent data search engine with a Python library that helps you find and add relevant features
> L27: ⭐️ Automated feature generation from the sources: feature generation with LLM‑based data augmentation, RNNs, and Gr
> L130: %pip install upgini

## 星数曲线

```mermaid
xychart-beta
    title "upgini/upgini 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-05"]
    y-axis "stars" 357 --> 362
    line [359, 358, 360, 361, 360, 360]
```

2026-11-02 359 → 2026-12-05 360（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5fe9e31fefed` · [字段定义](../../DATASET.md)*
