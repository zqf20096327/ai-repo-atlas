# tokencanopy/price

⭐ 10 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tokencanopy/price) · 个人维护

**100+ 平台 LLM 推理价格历史数据集，git 存档**

每 6 小时抓取并归一化 90 家平台约 1,197 个模型的推理价格（每百万 token 美元计），以 git 提交作为时间序列数据库，提供当前快照 CSV、按月追加的变更日志、原始 payload 存档与价格变动的 Atom 订阅源。数据来自 OpenRouter、AWS Bedrock 价格 API、Azure Retail Prices API 等公开源，无需 API key；收集与图表渲染由 GitHub Actions 定时执行，仅记录牌价，不含折扣价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23,709 条价格点、1,197 个模型、90 个平台，每 6 小时更新
- git 历史即时间序列：append-only 变更日志可重建完整价格阶梯
- 提供 prices.csv 等结构化 schema 与 Atom feed 订阅
- raw payload 存档支持对解析错误复现校验

## 适用场景

- 查询某模型在各平台的历史价格走势
- 对比同一开源模型在不同推理平台的价差
- 团队通过 Slack/Discord 订阅价格变动提醒

## 场景标签

 · 领域:LLM 基础设施/数据集

## 证据(README 行号)

> L3: **A public, machine-readable record of what LLM inference actually costs — and how that price changes over time.** R
> L89: |`data/current/prices.csv`|Today's normalized snapshot, long format, one row per price|
> L83: starts writing it down. So: every 6 hours, fetch, diff, commit.

## 星数曲线

```mermaid
xychart-beta
    title "tokencanopy/price 星数(近 3 点)"
    x-axis ["2026-10-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-10-18 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5bbba931f318` · [字段定义](../../DATASET.md)*
