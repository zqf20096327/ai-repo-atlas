# Hack23/cia

⭐ 248 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Hack23/cia) · [官网](https://hack23.com/cia-docs.html) · 组织维护

**面向公民/记者/研究者的瑞典政治活动 OSINT 数据分析平台**

Citizen Intelligence Agency 是一个开源 OSINT 平台，监控瑞典议会、政府与公共机构，数据覆盖 1971 年至今的官方开放数据源（Riksdagen API、选举署、世界银行、ESV）。核心机制包括 50 条行为风险检测规则、110 个数据库视图、6 种分析框架（时间、比较、模式识别、预测、网络、决策），以及政客记分板与趋势分析，每项指标可回溯至原始议会数据。技术栈为 Java/Spring/Vaadin/PostgreSQL，49+ Maven 模块，Apache 2.0 许可，受 Hack23 公开 ISMS 治理。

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

- 50 条行为风险规则覆盖政客、政党、委员会、部委与决策
- 110 个数据库视图与 6 种分析框架
- 聚合 4 个官方 OSINT 数据源（Riksdagen/选举署/世界银行/ESV）
- 每个指标可回溯至原始议会来源

## 适用场景

- 查询政客与政党的长期表现与记分板数据
- 对瑞典议会决策与政府财务做趋势与风险分析
- 记者或研究者追溯指标对应的原始议会文件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L60: The **Citizen Intelligence Agency (CIA)** is an independent, volunteer-driven, open-source-intelligence (OSINT) pla
> L65: - ⚠️ **Risk assessment analytics** — 50 behavioral detection rules across politicians, parties, committees, ministr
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cd2566cf9a8c` · [字段定义](../../DATASET.md)*
