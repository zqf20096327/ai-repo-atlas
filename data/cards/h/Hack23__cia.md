# Hack23/cia

⭐ 248 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Hack23/cia) · [官网](https://hack23.com/cia-docs.html) · 组织维护

**面向公民/记者/研究者：分析瑞典政治活动的 OSINT 情报平台**

Citizen Intelligence Agency 是一个开源 OSINT 平台，读取瑞典议会、政府与公共机构的官方开放数据（可回溯至 1971 年），提供政治人物记分板排名、风险规则评估（50 条行为检测规则）、趋势分析（时间、比较、模式、预测、网络、决策 6 类框架）与 110 个数据库视图；技术栈为 Java/Spring/Vaadin/PostgreSQL，Apache 2.0 许可，按 Hack23 公开 ISMS 管理运行，不收集终端用户个人身份信息。导出 JSON 数据供同生态其他平台消费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 条风险规则与 6 类分析框架（含预测与模式识别）
- 110 个数据库视图（77 常规 + 33 物化）与 49+ Maven 模块架构
- 数据源为 Riksdagen、Valmyndigheten、World Bank、ESV 四类官方开放数据
- 按公开 ISMS（ISO 27001/NIST CSF 对齐）管理，Apache 2.0 许可

## 适用场景

- 跟踪瑞典议会议员、政党与委员会的投票与决策记录
- 对政治人物和政府部门进行风险规则评估与排名
- 基于 50 年议会数据做政治趋势与比较分析
- 向公民透明化展示政府绩效指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L60: The **Citizen Intelligence Agency (CIA)** is an independent, volunteer-driven, open-source-intelligence (OSINT) pla
> L107: |🧠 **Analysis Frameworks**|**6**|Temporal · Comparative · Pattern Recognition · Predictive · Network · Decision In
> L79: |🕵️ **Citizen Intelligence Agency (this repo)**|Sweden — full data backbone, 110 DB views, 50 risk rules, JSON expo

## 星数曲线

```mermaid
xychart-beta
    title "Hack23/cia 星数(近 8 点)"
    x-axis ["2026-10-21", "2026-10-23", "2026-10-29", "2026-11-01", "2026-12-18", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 240 --> 249
    line [241, 242, 241, 242, 246, 247, 248, 248]
```

2026-10-21 241 → 2027-01-01 248（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `531b8c3b0391` · [字段定义](../../DATASET.md)*
