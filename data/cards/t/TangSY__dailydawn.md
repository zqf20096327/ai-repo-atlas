# TangSY/dailydawn

⭐ 67 · Python · 推送 2026-12-06 · [GitHub](https://github.com/TangSY/dailydawn) · [官网](https://dailydawn.dev) · 个人维护 · 中文 README

**面向独立开发者的每日 AI 趋势双语日报**

每天 UTC 00:00 由 GitHub Actions 定时运行的自动化日报流水线：从 Hacker News、GitHub Trending、Product Hunt、Reddit、HuggingFace、V2EX、Google Trends 7 个信号源抓取 150+ 条原始信号，跨源去重后分入 5 个维度，每个维度由一个 agent 深挖，主笔合成为约 5000 中文字/5500 英文词的中英双语日报，含 20 个动态生成的深度小节与三级构建建议。产物通过网站、邮件订阅、RSS/JSON Feed 分发，每日约 18 次 LLM 调用，零数据库，约 1500 行 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 信号源每日抓取 150+ 条信号，任一源失败自动跳过
- 5 维度 × agent 深挖 → 主笔合成的多 agent 流水线
- 中英双语产出，网站/邮件/RSS/JSON Feed 多渠道分发
- OpenAI 兼容网关接入，任意 LLM 后端可替换

## 适用场景

- 每天早上替代手工翻 HN/PH/Reddit 拼接行业动态
- 独立开发者获取本周构建方向与风险提示
- 跟踪竞品与需求信号做竞争情报

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L28: DailyDawn 替你把这件事干完：每天 UTC 00:00 自动从 7 个信号源抓 150+ 条原始信号，跨源去重后分进 5 个维度（**发现机会 / 技术选型 / 竞争情报 / 需求雷达 / 趋势判断**），每个维度派一个 
> L79: 每天约 18 次 LLM 调用，走任意 OpenAI 兼容网关（DeepSeek / OpenAI / Doubao 等都行）。
> L83: - **Python 3.12** · `httpx` · `asyncio` 全异步

## 星数曲线

```mermaid
xychart-beta
    title "TangSY/dailydawn 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-12-07"]
    y-axis "stars" 66 --> 70
    line [69, 68, 67, 67]
```

2026-11-07 69 → 2026-12-07 67（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c946cf835bdc` · [字段定义](../../DATASET.md)*
