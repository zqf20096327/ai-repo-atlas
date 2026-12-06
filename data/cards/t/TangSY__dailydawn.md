# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-05 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**面向独立开发者的中英双语 AI 趋势日报生成器**

基于 GitHub Actions 每日 UTC 00:00 调度的自动化日报流水线：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 共 7 个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，各维度由独立 agent 深挖，经约 18 次 LLM 调用合成约 5000 中文字的中英双语日报，含 20 个动态生成小节与三级构建建议。产出发布到网站并支持邮件订阅、RSS/JSON Feed；本地可 git clone 运行，零数据库依赖。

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

- 7 个信号源自动抓取，任一源失败自动跳过不阻塞流水线
- 5 个维度各派一个 agent 深挖，再由主笔合成日报
- 每日问题基于当日信号动态生成，附关键判断与反向视角
- 走任意 OpenAI 兼容 LLM 网关，约 1500 行 Python，零数据库

## 适用场景

- 每天早上快速了解独立开发领域的 AI 动态
- 获取今日/周末/更长线的分级构建建议
- 通过 RSS 或邮件订阅跟踪趋势关键词涨幅

## 场景标签

`网页抓取` `多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-12-06"]
    y-axis "stars" 66 --> 70
    line [69, 68, 67, 67]
```

2026-11-06 69 → 2026-12-06 67（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28fdf9898289` · [字段定义](../../DATASET.md)*
