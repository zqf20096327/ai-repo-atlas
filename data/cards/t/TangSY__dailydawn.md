# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-20 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**为独立开发者生成中英双语 AI 趋势日报的自动化流水线**

每日 UTC 00:00 由 GitHub Actions 触发，从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 七个信号源抓取 150+ 条原始信号，跨源去重后分入五个维度，每个维度由一个 agent 深挖，主笔合成约 5000 中文字的中英双语日报，含 20 个当日动态生成的深度小节与三级构建建议。技术栈为 Python 3.12 异步实现，约 1500 行代码、零数据库，每日约 18 次 LLM 调用；订阅与邮件分发在另一私有仓库，本地以 git clone 加 pip 依赖方式运行。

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
- 五维度多 agent 分工 + 主笔合成的日报生成流程
- 中英双语输出，提供网站、RSS/JSON Feed 与邮件订阅渠道
- OpenAI SDK 兼容任意 LLM 网关（DeepSeek/OpenAI/豆包等）

## 适用场景

- 每天早晨替代手工翻阅 HN、Product Hunt、GitHub Trending 等多个信息源
- 独立开发者获取当周该做什么、避开什么的构建建议
- 关注 AI 赛道竞争情报与技术选型信号
- 以 RSS 或邮件订阅形式获取每日 AI 动态

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。
> L97: pip install -r requirements.txt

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `de9be05ce983` · [字段定义](../../DATASET.md)*
