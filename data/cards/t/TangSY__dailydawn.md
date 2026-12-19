# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-18 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**面向独立开发者的中英双语 AI 趋势日报生成器**

DailyDawn 是一条自动日报流水线：每天 UTC 00:00 由 GitHub Actions 定时触发，从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 共 7 个信号源并发抓取 150+ 条原始信号，跨源去重后分入 5 个维度，由多个 agent 分维度深挖、主笔合成为约 5000 中文字/5500 英文词的结构化日报，含 20 个当日动态生成的深度小节与三级构建建议。任一数据源失败自动跳过；每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关；Web 订阅/邮件分发层在另一私有仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个信号源自动抓取，去重后按 5 个维度分派 agent 深挖并合成日报
- 每日约 18 次 LLM 调用，兼容任意 OpenAI 兼容网关（DeepSeek/OpenAI/豆包等）
- GitHub Actions cron 调度，Python 全异步，零数据库，约 1500 行代码
- 产出中英双语文本，提供网站、邮件订阅、RSS/JSON Feed 多种分发渠道

## 适用场景

- 替代每天手工翻阅 HN、Product Hunt、GitHub Trending 等多个信息源
- 为独立开发者提供每日技术选型与机会线索的中文阅读材料
- 自部署一套定时聚合多源信号并生成结构化简报的流水线

## 场景标签

`网页抓取` `工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-20 67 → 2026-12-19 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7fa9d08ad014` · [字段定义](../../DATASET.md)*
