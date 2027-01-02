# arielshakaramiro/trending-ai-repos

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub 上趋势 AI 仓库并生成周度分析报告**

由 GitHub Actions 每日自动运行的仓库追踪器：抓取 GitHub trending 页面，经 GitHub API 补充 topics/许可证/创建日期，按 AI 相关 topic 或关键词分类后写入 CSV；每周一汇总语言分布、上升 topic 与最持续上榜仓库，生成带图表的周报。数据与报告随仓库提交，可直接用 pandas 读取 CSV 分析；分类规则与抓取范围可通过 config.json 定制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每日自动抓取 trending 并追加 CSV，周一自动生成周报
- 基于 topic/关键词的 AI 分类，全部 trending 仓库入库以计算 AI 占比
- trending 页面解析失败时回退到 Search API 并标记 search-fallback
- config.json 可自定义 AI topic、关键词与抓取语言范围

## 适用场景

- 查看每天有哪些 AI 仓库在 GitHub 趋势榜上
- 按周分析 AI 领域上升的话题和主流语言
- 用 pandas 直接读取 CSV 做自己的趋势分析
- 按需扩展追踪的语言榜单

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L5: Every morning a GitHub Actions workflow reads the GitHub trending page, looks up each repository's topics, flags the
> L101: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-04 21 → 2027-01-02 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fbdd950aeb1d` · [字段定义](../../DATASET.md)*
