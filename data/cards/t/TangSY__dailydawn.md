# TangSY/dailydawn

⭐ 68 · Python · 推送 2026-12-27 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**面向独立开发者的中英双语 AI 趋势日报生成流水线**

每日 UTC 00:00 由 GitHub Actions 定时运行：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，每个维度由一个 agent 深挖，再由主笔合成约 5000 中文字/5500 英文词的结构化双语日报，含 20 个动态生成的小节与三级构建建议。LLM 调用走任意 OpenAI 兼容网关；产出以网页、RSS/JSON Feed、邮件订阅形式发布，也可本地克隆运行。Web 订阅层在另一私有仓库。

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

- 7 个信号源并发抓取、跨源去重，单源失败自动跳过
- 5 维度各派一个 agent 深挖，主笔合成结构化日报
- 每天约 18 次 LLM 调用，OpenAI SDK 兼容任意网关
- GitHub Actions 全自动调度，~1500 行 Python、零数据库

## 适用场景

- 每天早晨获取一份面向独立开发者的 AI 趋势摘要
- 通过 RSS/JSON Feed 或邮件订阅持续跟踪信号
- 克隆仓库用自有 LLM API key 本地生成日报

## 场景标签

`多智能体` `网页抓取` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。
> L84: - **OpenAI SDK** 兼容任意 LLM 网关

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-29 67 → 2026-12-28 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `41910144f3a2` · [字段定义](../../DATASET.md)*
