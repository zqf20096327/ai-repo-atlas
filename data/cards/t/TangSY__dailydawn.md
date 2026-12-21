# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-20 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**给独立开发者的每日中英双语 AI 趋势日报**

自动化流水线每天 UTC 00:00 从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个源抓取 150+ 条信号，跨源去重后分入 5 个维度，各维度由 agent 深挖，再由主笔合成约 5000 中文字的中英双语日报，含 20 个动态生成的深度小节与三级构建建议。由 GitHub Actions 定时调度，LLM 调用走任意 OpenAI 兼容网关，零数据库，任一源失败自动跳过。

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

- 7 个信号源并发抓取、跨源去重、5 维度分派 agent 深挖后合成日报
- 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek/OpenAI/豆包等）
- 三级构建建议（2 小时/周末/长线）+ Google Trends 关键词涨幅
- 约 1500 行 Python，零数据库，GitHub Actions 全自动调度

## 适用场景

- 替代每天手工翻 HN、Product Hunt、GitHub Trending 拼凑情报
- 了解独立开发者视角的本周构建机会与风险
- 通过 RSS/邮件订阅接收中英双语 AI 日报

## 场景标签

`工作流自动化` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-22 67 → 2026-12-21 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f51b6bbc3555` · [字段定义](../../DATASET.md)*
