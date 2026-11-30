# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-11-29 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**独立开发者的 AI 趋势双语日报：自动生成每日构建建议**

DailyDawn 是一个自动生成中英双语 AI 趋势日报的项目：每天 UTC 00:00 由 GitHub Actions 从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源抓取 150+ 条原始信号，去重后分入五个维度，每个维度由一个 agent 深挖，再合成约 5000 中文字的日报，含 20 个动态生成的深度小节与三级构建建议。约 18 次 LLM 调用走 OpenAI 兼容网关，零数据库，Python 全异步实现。订阅与邮件分发在另一私有仓库，本地可通过 git clone 与 pip 安装运行。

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

- 每天从 7 个信号源抓取 150+ 条信号，跨源去重分入 5 个维度
- 每维度一个 agent 深挖，主笔合成 20 个动态深度小节的中英双语日报
- GitHub Actions 定时调度，任一数据源失败自动跳过
- OpenAI SDK 兼容任意 LLM 网关，约 1500 行 Python，零数据库

## 适用场景

- 每天快速了解 AI 领域值得构建的机会与竞争情报
- 获取本周独立开发者可执行的构建建议分级清单
- 通过 RSS/JSON Feed 或邮件订阅追踪开源生态动向

## 场景标签

`AI 写作` `多智能体` `网页抓取` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-20", "2026-11-30"]
    y-axis "stars" 66 --> 70
    line [69, 68, 67, 67]
```

2026-10-28 69 → 2026-11-30 67（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1406a5fa334f` · [字段定义](../../DATASET.md)*
