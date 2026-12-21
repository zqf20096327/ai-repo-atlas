# Drix10/ai-resources

⭐ 143 · JavaScript · CC-BY-4.0 · 推送 2026-12-20 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**为开发者/AI 用户提供可检索的 AI 新闻简报档案库**

每日从人工挑选的 X 列表抓取，按 41 个类别生成简报，经事实门校验数字、版本与名称后以 Markdown 提交，累计 100,000+ 条（2024 年 11 月起）。提供 MCP 服务器（search_briefings 等六个工具）与 Agent Skill 供 Claude、Cursor、VS Code 等客户端检索，也可 git clone 用于 RAG、评测或离线索引，另有博客、RSS、JSON API 与 Hugging Face 数据集。限制：旧简报无来源链接，机器生成内容可能有误。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100,000+ 条简报覆盖 41 个类别，CC BY 4.0 许可
- 事实门机制拒收数字/版本/名称与来源不符的简报
- MCP 服务器提供 search_briefings/latest/trending 等六个检索工具
- 流水线与博客代码 MIT 许可，可用自己的列表自行运行

## 适用场景

- 让 AI 代理检索某个模型或公司本周发布了什么并附来源引用
- git clone 全量档案用于 RAG、评测或离线索引
- 按类别订阅 RSS 追踪某主题的 AI 动态
- 查看 SIGNALS.md 了解本周高频出现的名称

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L42:  An agent with the ai-resources MCP server answers what shipped with Nano Banana 3 this week: one search_briefings 
> L48: |MCP tool|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21"]
    y-axis "stars" 132 --> 144
    line [133, 134, 135, 136, 138, 139, 141, 143]
```

2026-11-22 133 → 2026-12-21 143（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e51afb5f212` · [字段定义](../../DATASET.md)*
