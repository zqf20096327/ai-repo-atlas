# arielshakaramiro/trending-ai-repos

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub 趋势 AI 仓库并做周度话题分析**

通过 GitHub Actions 每日抓取 GitHub trending 页面，读取仓库 topics 并以 AI 关键词/话题分类，逐日追加到 CSV；每周一生成报告含语言分布、上升话题榜与持续在榜仓库，附图表。抓取失败时有 Search API 回退机制。运行无需任何 secret（用内置 GITHUB_TOKEN），也支持本地以 Python 脚本运行，数据可直接以 pandas 读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动采集趋势仓库并按 AI 话题分类标记
- 周度报告：语言占比、话题升降榜、持续在榜仓库
- GitHub Actions 自动运行，无需配置 secret
- CSV 数据开放，附 pandas 读取示例

## 适用场景

- 了解本周 GitHub 上 AI 仓库的上升话题与主流语言
- 获取每日 AI 趋势仓库的原始数据做二次分析
- 配置 config.json 自定义 AI 分类口径与追踪范围

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L100: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 24
    line [19, 20, 21, 22, 23, 23]
```

2026-11-27 19 → 2026-12-26 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `be6050e7d823` · [字段定义](../../DATASET.md)*
