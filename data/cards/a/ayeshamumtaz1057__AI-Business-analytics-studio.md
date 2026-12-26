# ayeshamumtaz1057/AI-Business-analytics-studio

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ayeshamumtaz1057/AI-Business-analytics-studio) · [官网](https://ai-business-analytics-studio-nevsltyu5qtzhgcrzhxzak.streamlit.app/) · 个人维护

**给业务用户上传数据即得 AI 洞察仪表盘与报告的分析平台**

基于 Streamlit 构建的业务数据分析应用：上传 CSV/Excel/JSON/ZIP/SQLite/SQL 数据后，提供数据画像、清洗、转换、KPI 仪表盘、14 种图表、预测（四模型）、异常检测、RFM 客户分群与产品分析，并生成 PDF/Excel/CSV/PowerPoint 报告。AI 部分通过 Gemini 生成洞察摘要与自然语言问答（生成 pandas 表达式经沙箱执行）；无 API key 时回退到内置离线规则引擎，全部模块仍可运行。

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

- 列名零硬编码：正则+dtype 评分自动识别列语义角色
- Gemini 驱动洞察报告与自然语言问答，沙箱限制表达式执行范围
- 无 API key 时确定性离线分析引擎接管全部 AI 功能
- 面向高管报告的 PDF/Excel/PPT 多格式生成

## 适用场景

- 上传销售数据快速生成 KPI 仪表盘与增长趋势
- 用自然语言提问并获得基于实际数据的回答
- 对客户做 RFM 分群、CLV 估算与流失风险识别
- 一键产出可直接呈报的 PDF/PPT 分析报告

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L128: |**AI**|Google Gemini|`gemini-2.0-flash` by default, with a deterministic offline fallback|
> L219: Question ──► Gemini writes ONE pandas expression
> L230: Without an API key, a deterministic rule engine takes over. It writes the same eight report sections

## 星数曲线

```mermaid
xychart-beta
    title "ayeshamumtaz1057/AI-Business-analytics-studio 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d5e8e130d774` · [字段定义](../../DATASET.md)*
