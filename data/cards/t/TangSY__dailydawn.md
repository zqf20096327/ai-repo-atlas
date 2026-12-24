# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-23 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者生成的中英双语 AI 趋势日报**

每日 UTC 00:00 由 GitHub Actions 调度的自动日报流水线：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，各维度由一个 agent 深挖，主笔合成约 5000 中文字/5500 英文词的结构化双语日报，含 20 个当日动态生成的深度小节与三级构建建议。每天约 18 次 LLM 调用，走 OpenAI 兼容网关；零数据库，任一数据源失败自动跳过。面向想知道每日该做什么的独立开发者。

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

- 7 个信号源抓取 150+ 条信号，跨源去重后分 5 个维度分析
- 每个维度一个 agent 深挖，主笔合成中英双语日报
- 约 18 次 LLM 调用/天，兼容任意 OpenAI 兼容网关
- 支持网站、邮件订阅、RSS/JSON Feed 多渠道阅读

## 适用场景

- 每天早上替代手工翻 HN/Product Hunt/GitHub Trending 拼凑当日动态
- 获取面向独立开发者的三级构建建议（今日/周末/本周）
- 跟踪跨源关键词的 Google Trends 7 日涨幅捕捉买家意图
- 通过 RSS 或邮件订阅接收双语技术趋势简报

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-25 67 → 2026-12-24 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `edddac81ec65` · [字段定义](../../DATASET.md)*
