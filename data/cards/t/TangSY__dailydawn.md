# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-22 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者每日生成中英双语 AI 趋势日报的自动化流水线**

一个部署在 GitHub Actions 上的日报生成流水线：每天 UTC 00:00 从 HN、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 共 7 个源并发抓取 150+ 条信号，去重后分入 5 个维度，每维度由一个 agent 深挖，主笔合成约 5000 中文字的中英双语日报，含 20 个动态生成的小节与三级构建建议。每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关；单源失败自动跳过；约 1500 行 Python，零数据库，Web 订阅层在另一私有仓库。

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

- 每天从 7 个信号源抓取 150+ 条原始信号，跨源去重后分 5 个维度
- 每个维度一个 agent 深挖，主笔合成结构化双语日报（20 个动态小节）
- 三级构建建议：今日 2 小时 / 周末扩展 / 本周长线赌注
- 单源失败自动跳过不阻塞，指数退避重试

## 适用场景

- 每天早上替代手工翻阅 HN/Product Hunt/Reddit 等多个站点
- 独立开发者寻找本周可构建的方向与需求信号
- 以 RSS 或邮件订阅中英双语 AI 趋势摘要

## 场景标签

`工作流自动化` `网页抓取` `AI 写作` `多智能体` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bc0c238838c5` · [字段定义](../../DATASET.md)*
