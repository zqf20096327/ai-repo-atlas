# ayeshamumtaz1057/AI-Business-analytics-studio

⭐ 20 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ayeshamumtaz1057/AI-Business-analytics-studio) · [官网](https://ai-business-analytics-studio-nevsltyu5qtzhgcrzhxzak.streamlit.app/) · 个人维护

**面向业务用户：上传表格数据即得仪表盘、AI 洞察与报告**

基于 Streamlit 的商业数据分析平台：上传 CSV/Excel/JSON/ZIP/SQLite/SQL 数据后自动完成画像、清洗（带撤销栈）、转换，生成九项 KPI 仪表盘、14 种图表、四模型预测（回测 MAE/MAPE、95% 置信带）、异常检测（Z-score/IQR/Isolation Forest）、RFM 客户分群，并可导出 PDF/Excel/CSV/PowerPoint 报告。AI 部分默认用 Google Gemini 生成八段式洞察与自然语言查询（生成 pandas 表达式并经安全过滤执行）；无 API key 时回退到确定性离线规则引擎，全部模块仍可用。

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

- 无 API key 时回退离线规则引擎，全部模块仍可用
- 自然语言查询：Gemini 生成 pandas 表达式，经禁止模式正则 screened 后执行
- 语义角色列映射层：按正则+dtype 打分自动识别 date/revenue 等角色，可人工覆盖
- 仅发送聚合摘要而非原始行数据到 Gemini

## 适用场景

- 上传销售数据快速生成 KPI 仪表盘和董事会级 PDF 报告
- 用自然语言提问从自己的数据里查答案
- 对客户做 RFM 分群、CLV 估算与流失风险分析
- 无 API key 环境下离线完成整套分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A mini Power BI + ChatGPT for business data — built entirely in Python.**
> L128: |**AI**|Google Gemini|`gemini-2.0-flash` by default, with a deterministic offline fallback|
> L219: Question ──► Gemini writes ONE pandas expression

## 星数曲线

```mermaid
xychart-beta
    title "ayeshamumtaz1057/AI-Business-analytics-studio 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-21"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-22 18 → 2026-12-21 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6553a1dbae57` · [字段定义](../../DATASET.md)*
