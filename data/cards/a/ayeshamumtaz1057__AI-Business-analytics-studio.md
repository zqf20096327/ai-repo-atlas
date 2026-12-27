# ayeshamumtaz1057/AI-Business-analytics-studio

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ayeshamumtaz1057/AI-Business-analytics-studio) · [官网](https://ai-business-analytics-studio-nevsltyu5qtzhgcrzhxzak.streamlit.app/) · 个人维护

**上传业务数据即得仪表盘、AI 洞察、预测与报告的分析平台**

基于 Streamlit 的业务数据分析平台：上传 CSV/Excel/JSON/SQL 数据后自动完成剖析、清洗、转换，生成九项 KPI 仪表盘、14 类图表、7–365 期预测（含回测精度与置信带）、多方法异常检测、RFM 客户分层，并可导出 PDF/Excel/PowerPoint 报告。AI 部分调用 Gemini 生成洞察摘要与自然语言问答（生成单个经安全筛选的 pandas 表达式），无 API key 时切换到本地规则引擎的离线分析师模式，仅聚合摘要而非原始行发送外部。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义角色自动映射列名，适配任意表头命名的业务数据
- 四种预测模型带回测 MAE/MAPE 与 95% 置信带
- 无 Gemini key 时以本地规则引擎提供全部功能的离线分析师模式
- 自然语言问答经禁止模式正则与沙箱化执行

## 适用场景

- 把电商/财务表格数据一键变成 KPI 仪表盘和可汇报的 PDF 报告
- 用自然语言问销售数据中的具体问题
- 对收入时间序列做预测和异常监测
- 对客户做 RFM 分层与流失风险评估

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Upload your business data. Get a dashboard, AI insights, forecasts and board-ready reports in minutes.
> L75:  ✨ AI Insights Executive summary, key trends, best and worst products, sales opportunities, business risks, custome
> L208: The app builds a compact **data brief** — KPIs, monthly revenue, top categories, regions, products,

## 星数曲线

```mermaid
xychart-beta
    title "ayeshamumtaz1057/AI-Business-analytics-studio 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `558ba2d728df` · [字段定义](../../DATASET.md)*
