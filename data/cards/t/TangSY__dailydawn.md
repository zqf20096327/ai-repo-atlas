# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-22 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**独立开发者的每日 AI 趋势双语日报**

自动抓取 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源，每天 UTC 00:00 经 GitHub Actions 定时运行：跨源去重后分入五个维度，每个维度由 agent 深挖，约 18 次 LLM 调用合成中英双语结构化日报，含 20 个动态生成的小节与三级构建建议。以 git clone 源码方式本地运行，Python 实现、无数据库，Web 订阅分发层在另一私有仓库。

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

- 每日 UTC 00:00 自动抓取 7 个信号源 150+ 条原始信号并跨源去重
- 每维度派一个 agent 深挖，主笔合成约 5000 中文字/5500 英文词的双语日报
- 20 个深度小节基于当日信号动态生成，附三级构建建议与风险提示
- 走任意 OpenAI 兼容网关（DeepSeek/OpenAI/Doubao 等），MIT 许可

## 适用场景

- 每天早上快速了解 AI 生态中值得关注与规避的方向
- 为独立开发选题提供竞争情报与需求信号
- 通过邮件订阅或 RSS 跟踪每日双语 AI 简报

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-24 67 → 2026-12-23 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `096fab44ef42` · [字段定义](../../DATASET.md)*
