# Drix10/ai-resources

⭐ 145 · JavaScript · CC-BY-4.0 · 推送 2026-12-25 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**AI 新闻简报开源档案：给 agent 提供可溯源的 10 万条事实简报**

每日从人工挑选的 X 列表读取 41 个类别的强帖，为每条生成简报并经事实门校验数字/版本/名称与原帖一致后以 PR 提交。档案含 2024 年 11 月以来 10 万余条 Markdown 简报，CC BY 4.0 许可。提供 MCP server（npm 包）与 Agent Skill 供 Claude Code、Cursor、VS Code 等客户端检索，另支持 git clone 全量取用做 RAG/评测/离线索引，也可经博客、RSS、JSON API、Hugging Face 数据集读取。局限：机器撰写仍可能出错，2024 至 2026 年中的旧简报无源帖链接。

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

- 100,000+ 条带日期简报，41 个类别，纯 Markdown，CC BY 4.0
- 事实门校验：数字、单位、版本、名称须存在于源帖，否则退回
- MCP server 提供 search_briefings/latest/timeline/trending 等 9 个工具，无需 key 或账号
- pipeline 与博客代码以 MIT 许可同仓托管，可自建副本

## 适用场景

- 让 AI agent 检索本周各领域发布了什么模型与产品并给出可引用来源
- 把全量档案 git clone 下来做 RAG、评测或离线索引
- 跟踪某公司/实验室在指定时间窗内的动态
- 通过 weekly/signals 查看本周上升的名称与报道量

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L50: |`search_briefings(query, category?, limit?, since?, until?, source?, page?)`|Keyword search, newest first. All wor
> L66: Nobody types these. The pipeline and the blog both live in this repository under MIT, so you can run your own copy 

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 134 --> 146
    line [135, 136, 138, 139, 141, 143, 144, 145, 145]
```

2026-11-27 135 → 2026-12-26 145（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3e778452e1e2` · [字段定义](../../DATASET.md)*
