# TangSY/dailydawn

⭐ 68 · Python · 推送 2026-12-31 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者自动生成的中英双语 AI 趋势日报**

DailyDawn 是一套每天 UTC 00:00 由 GitHub Actions 调度的日报生成流水线：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源并发抓取 150+ 条信号，跨源去重后分入五个维度，每个维度由一个 agent 深挖，再由主笔合成约 5000 中文字/5500 英文词的结构化双语日报，含 20 个动态生成的深度小节与三级构建建议。每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关，零数据库，产出以静态文件归档并支持 RSS/JSON Feed 与邮件订阅。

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

- 7 个信号源自动抓取 150+ 条信号并跨源去重
- 5 个维度各由一个 agent 深挖后由主笔合成日报
- 中英双语输出，支持 RSS/JSON Feed 与邮件订阅
- GitHub Actions 定时调度，零数据库，约 1500 行 Python

## 适用场景

- 独立开发者每天早上快速了解技术趋势与机会信号
- 替代手工翻阅 HN、Product Hunt、GitHub Trending 等多个站点
- 订阅日报获取本周构建建议与竞争情报

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9dd0b52957fc` · [字段定义](../../DATASET.md)*
