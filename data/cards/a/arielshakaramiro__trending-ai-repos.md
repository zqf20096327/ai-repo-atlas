# arielshakaramiro/trending-ai-repos

⭐ 24 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub 上 AI 仓库趋势，并输出周度分析报告**

通过 GitHub Actions 每日抓取 GitHub trending 页面，读取各仓库 topics 并用关键词/主题分类器标记 AI 相关仓库，逐日追加到 CSV；每周一汇总生成含语言占比、上升主题、持续上榜仓库的周报与图表。提供 pandas 读取原始数据的示例、config.json 自定义 AI 判定标准，解析失败时回退到 Search API 保证数据不断档。维护方式为自动提交，无需额外密钥。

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

- GitHub Actions 每日自动抓取 trending 并写入 CSV
- 基于 topics 与关键词的 AI 仓库分类器，可经 config.json 自定义
- 周度报告含语言占比、topic movers 与新增主题
- trending 页解析失败时回退 Search API 并标记 search-fallback

## 适用场景

- 查看每天 GitHub 上有哪些 AI 仓库在升温
- 用 pandas 分析一段时间内 AI 趋势数据
- 跟踪 agent、claude-code 等主题的周度热度变化

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L104: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-12-01 19 → 2026-12-30 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d71dd7b14c34` · [字段定义](../../DATASET.md)*
