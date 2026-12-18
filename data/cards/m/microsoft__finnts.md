# microsoft/finnts

⭐ 284 · R · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/finnts) · [官网](https://microsoft.github.io/finnts) · 组织维护

**为财务时间序列生成自动化预测的 R 包**

finnts 是微软的自动化金融预测框架，以 R 包形式发布在 CRAN，可扩展到一般时间序列预测问题。内置 AI agent 充当虚拟数据科学家以优化预测准确性，自动化特征工程、特征选择、回测与模型选择，提供 25+ 单变量与多变量模型，支持日/周/月/季/年频率及外部回归变量，并通过 Azure 集成在云端并行运行数千条时间序列。另提供 Finn skill 供 GitHub Copilot、Codex 等编码 agent 免写 R 代码安装运行并解释结果。要求 R 4.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI agent 自动优化预测准确性
- 自动化特征工程、特征选择、回测与模型选择，提供 25+ 模型
- Azure 集成云端并行运行数千条时间序列
- Finn skill 供编码 agent 代为安装运行与解释结果

## 适用场景

- 企业财务指标的时间序列预测
- 批量并行预测数千条时间序列
- 不会写 R 代码时让编码 agent 代跑预测并解读结果

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: The Microsoft Finance Time Series Forecasting Framework, aka finnts or Finn, is an automated forecasting framework f
> L7: - Built in AI agent that can act as your own virtual data scientist, always optimizing for the most accurate forecas
> L10: - Azure integration to run thousands of time series in parallel within the cloud.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/finnts 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-02", "2026-12-16", "2026-12-18"]
    y-axis "stars" 281 --> 285
    line [283, 282, 283, 284, 284]
```

2026-11-19 283 → 2026-12-18 284（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `810a7b5a77d8` · [字段定义](../../DATASET.md)*
