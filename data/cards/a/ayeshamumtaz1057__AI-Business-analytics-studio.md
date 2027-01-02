# ayeshamumtaz1057/AI-Business-analytics-studio

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ayeshamumtaz1057/AI-Business-analytics-studio) · [官网](https://ai-business-analytics-studio-nevsltyu5qtzhgcrzhxzak.streamlit.app/) · 个人维护

**上传业务数据即得仪表盘、AI 洞察、预测与 PDF 报告的分析平台**

基于 Streamlit 的商业数据分析平台：上传 CSV/Excel/JSON/SQL 数据后自动完成数据画像、清洗、转换、KPI 仪表盘、14 种图表、预测（4 模型、回测 MAE/MAPE）、异常检测（Z-score/IQR/Isolation Forest）、客户 RFM 分群与产品分析。AI 部分调用 Google Gemini 生成洞察报告与自然语言问答，无 API key 时回退到内置离线规则引擎，仅发送聚合摘要不发送原始行。支持 Docker 部署、用户注册/访客模式与历史记录。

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

- 自然语言问答经正则白名单审查后生成 pandas 表达式执行
- 无 Gemini key 时离线规则引擎接管全部功能
- 语义角色列映射：不硬编码列名，适配任意表格数据
- PDF/Excel/CSV/PowerPoint 四种格式报告生成

## 适用场景

- 上传销售数据快速得到 KPI 仪表盘与预测
- 用自然语言查询业务数据中销量下滑原因
- 生成面向管理层的 PDF/PowerPoint 分析报告
- 对客户做 RFM 分群与流失风险评估

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Upload your business data. Get a dashboard, AI insights, forecasts and board-ready reports in minutes.
> L128: |**AI**|Google Gemini|`gemini-2.0-flash` by default, with a deterministic offline fallback|

## 星数曲线

```mermaid
xychart-beta
    title "ayeshamumtaz1057/AI-Business-analytics-studio 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-03 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b8d1cd52e24a` · [字段定义](../../DATASET.md)*
