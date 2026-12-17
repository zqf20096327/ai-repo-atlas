# siqiwang0712-commits/financial-risk-agent

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/siqiwang0712-commits/financial-risk-agent) · [官网](https://financial-risk-agent.vercel.app) · 个人维护 · 中文 README

**基于 SEC 财报的证据可溯源金融风险分析与复核工具**

FinRisk Guardian 从 SEC 年报等企业文件中检索事实，将受限的 LLM 解读与确定性财务分析、版本化规则和可审计证据链结合，输出含 PDF 报告、指标 CSV、分析 JSON 与决策证书的结果。网页版无需安装即可用 OpenAI 或 DeepSeek 自带 key 分析；也支持本地 PostgreSQL 私有工作区与可搜索 PDF 上传。离线示例无需 API key。决策授权依赖有效的 AssuranceResult，运行时策略为启发式且指数未校准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 检索 SEC 年报、比对财务报表并核验披露引文
- 输出决策证书（certificate digest）绑定内容
- 确定性与 LLM 结合：规则提案、AssuranceResult 授权最终决策
- 附带 FinRiskBench 与可复现的历史实验及统计审计

## 适用场景

- 输入股票代码生成公司财务风险复核报告
- 上传 PDF 在私有工作区内做离线分析留痕
- 复现历史实验并核查统计审计结果

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: Evidence-grounded financial analysis and risk review.
> L9: Choose OpenAI or DeepSeek, enter your own key and a ticker such as AAPL, then select **Analyze company**. FinRisk re
> L50: The SEC adapter normalizes facts. Rules propose an assessment. Only a valid `AssuranceResult` can authorize a final

## 星数曲线

```mermaid
xychart-beta
    title "siqiwang0712-commits/financial-risk-agent 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-29", "2026-12-09", "2026-12-15", "2026-12-17"]
    y-axis "stars" 70 --> 77
    line [76, 75, 71, 72, 73, 73]
```

2026-11-18 76 → 2026-12-17 73（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ea7ee8a23f26` · [字段定义](../../DATASET.md)*
