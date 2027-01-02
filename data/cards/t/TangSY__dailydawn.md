# TangSY/dailydawn

⭐ 68 · Python · 推送 2027-01-01 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者自动生成中英双语 AI 趋势日报**

一个由 GitHub Actions 每日 UTC 00:00 调度的内容生成流水线：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 共 7 个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，各维度由一个 agent 深挖，再由主笔合成约 5000 中文字的双语日报，含 20 个动态生成的深度小节与三级构建建议。每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关；约 1500 行 Python，无数据库；产出发布至网站、RSS/JSON Feed 与邮件订阅。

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

- 7 个信号源并发抓取 150+ 条信号，跨源去重后分 5 个维度
- 每维度一个 agent 深挖，主笔 agent 合成结构化双语日报
- 20 个小节的问题基于当日信号动态生成，含三级构建建议与反向视角
- GitHub Actions 全自动调度，零数据库，任一源失败自动跳过

## 适用场景

- 每天早晨快速了解独立开发领域值得做什么、该避开什么
- 获取 HN、Product Hunt、Reddit 等多源聚合的竞争情报与需求雷达
- 订阅中英双语日报或通过 RSS 读取每日归档

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-12-04 67 → 2027-01-02 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9c8a42b7875c` · [字段定义](../../DATASET.md)*
