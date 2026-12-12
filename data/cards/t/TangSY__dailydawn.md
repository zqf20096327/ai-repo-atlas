# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-11 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者生成每日中英双语 AI 趋势日报的自动化流水线**

每天 UTC 00:00 由 GitHub Actions 定时触发，从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，每个维度由一个 agent 深挖，再由主笔合成约 5000 中文字/5500 英文词的结构化双语日报，含 20 个当日动态生成的深度小节与三级构建建议。全异步 Python 实现，约 1500 行、零数据库，约 18 次 LLM 调用走 OpenAI 兼容网关，任一数据源失败自动跳过。Web 订阅/邮件分发层在私有仓库。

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

- 7 个信号源自动抓取 150+ 条信号，跨源去重后按 5 个维度组织
- 5 个维度 agent 深挖 + 主笔合成，每天约 18 次 LLM 调用
- 20 个小节基于当日信号动态生成，每天不重复
- GitHub Actions 全自动调度，产出中文/英文双版本，支持 RSS/JSON Feed

## 适用场景

- 每天早晨快速了解 HN、Product Hunt、GitHub Trending 等多源的 AI 动态
- 独立开发者寻找本周可动手构建的方向与风险提示
- 通过邮件或 RSS 订阅中英双语 AI 趋势日报

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L30: 每篇约 5000 中文字 / 5500 英文词，包含：
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-12-12"]
    y-axis "stars" 66 --> 69
    line [68, 67, 67]
```

2026-11-13 68 → 2026-12-12 67（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e12850e6b5fe` · [字段定义](../../DATASET.md)*
