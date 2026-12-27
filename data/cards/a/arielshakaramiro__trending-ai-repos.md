# arielshakaramiro/trending-ai-repos

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**AI 开发者追踪 GitHub 每日趋势 AI 仓库的自动化数据集**

由 GitHub Actions 每日自动运行的追踪项目：抓取 GitHub trending 页面，读取各仓库 topics 并按 AI 关键词与 AI 主题标签分类，逐日追加到 CSV；每周一生成含语言占比、上升话题、最持久仓库的图表报告，通过 auto-commit 更新 README 实时视图。抓取失败时回退到官方 Search API。数据自 2026-10 起累计，可用 pandas 直接读取；分类口径经 config.json 可自定义。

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

- GitHub Actions 每日采集 trending 页并追加 CSV，无需配置 secrets
- 每周报告含语言分布、话题 movers、最持久仓库统计
- 提供 raw CSV 下载并用 pandas 分析的示例代码
- AI 分类规则与抓取范围可通过 config.json 自定义

## 适用场景

- 跟踪 GitHub 上 AI 相关仓库的每日趋势与热门话题变化
- 分析 AI 项目的主要开发语言与生态走向
- 把趋势 CSV 接入自己的分析流程做二次研究

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L103: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-25", "2026-12-27"]
    y-axis "stars" 18 --> 24
    line [19, 20, 21, 22, 23, 23]
```

2026-11-28 19 → 2026-12-27 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `38d726a4b4fb` · [字段定义](../../DATASET.md)*
