# Swellyhow/stock-Daily-Trading-Review

⭐ 10 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Swellyhow/stock-Daily-Trading-Review) · 个人维护 · 中文 README

**A股短线情绪交易的本地决策复盘工具，规则闸门+可选LLM解释**

本地运行的 Node.js 决策辅助系统：按固定顺序输出市场环境→情绪周期→题材/龙头→仓位闸门→买卖点的结构化结论，盘前计划、盘中结构、盘后复盘与逐笔台账全部落盘归档，并可用 rule-optimizer 对历史样本给出规则调整建议。硬闸门（confidence 阈值、禁止项）优先于一切结论；LLM 层（SiliconFlow DeepSeek）仅做新闻语义打分与解释，未配置 Key 时自动降级为本地规则。不接券商下单接口，规则阈值仅针对 A 股短线情绪生态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则与硬闸门本地可调参，LLM 只解释结论不能绕过闸门
- 盘前/盘中/盘后/逐笔 outcome 全流程归档与规则优化建议
- 东方财富公开接口采集 + 妙想/财联社/本地 stockdb 分级降级
- 本地 Web 界面：竞价工作台、涨停梯队、K 线、新闻列表、Key 管理

## 适用场景

- 每天自动生成盘前计划与盘后执行复盘、纪律分
- 把追涨、退潮中位接力等禁止项固化成规则做交易纪律训练
- 累积逐笔台账后统计某个 setup 在特定环境下的真实胜率
- 用新闻标题做题材催化打分，对照纯盘面强度打分

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **English:** A local-first Node.js decision-support system for A-share short-term sentiment trading — it turns publi
> L84: 3. **LLM 层是可选增强**：未配置 `SILICONFLOW_API_KEY` 时自动降级为本地规则解释，结论仍然可用，但语义催化与自然语言解释质量下降。

## 星数曲线

```mermaid
xychart-beta
    title "Swellyhow/stock-Daily-Trading-Review 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `745f367d0940` · [字段定义](../../DATASET.md)*
