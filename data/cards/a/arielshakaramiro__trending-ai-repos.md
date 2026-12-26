# arielshakaramiro/trending-ai-repos

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub 热门 AI 仓库并生成周度分析报告**

通过 GitHub Actions 定时抓取 GitHub trending 页面，获取各仓库 topics 并用关键词与 AI topic 规则分类是否属于 AI，逐日追加到 CSV；每周一汇总生成本周语言分布、上升话题、持续性最高仓库的报告与图表，解析失败时回退到 Search API 并标记来源。数据可直接以 CSV URL 用 pandas 读取。运行方式为 fork 后触发 Actions 或本地 pip 安装依赖后执行 tracker.py，无需配置 secrets。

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

- 每日抓取 GitHub trending 并按 AI topics/关键词分类，写入 CSV
- 每周自动生成语言分布、话题 movers 与持续性仓库报告
- 页面解析失败时回退官方 Search API 并标记 search-fallback
- 提供 config.json 自定义 AI 判定规则、话题过滤与抓取粒度

## 适用场景

- 我想每天了解哪些 AI 仓库正在 GitHub 上热门
- 用 pandas 直接分析这个仓库提供的每日趋势 CSV 数据
- 关注本周 AI 生态里哪些话题（如 agents、mcp）在上升

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L107: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision
> L108: 4. **Analyze weekly.** For each finished ISO week (Monday–Sunday):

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `510bdd5ff23a` · [字段定义](../../DATASET.md)*
