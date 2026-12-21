# arielshakaramiro/trending-ai-repos

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub 趋势 AI 仓库并生成周度分析报告的工具**

通过 GitHub Actions 每日读取 GitHub trending 页面，抓取各仓库 topics 并用 AI 主题/关键词规则分类，逐日写入 CSV；每周一生成含语言分布、主题升降、最持久仓库的分析报告与图表。数据可通过 pandas 直接读取 raw CSV 复用。分类规则与追踪范围可经 config.json 自定义；GitHub 页面解析失败时回退到 Search API。本地运行仅需 pip 安装依赖并执行 tracker.py。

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

- GitHub Actions 每日自动抓取并追加 CSV，每周自动生成图表报告
- 基于 AI topics 与关键词的仓库分类规则，可经 config.json 自定义
- trending 页解析失败时回退 Search API，保证每日数据不为空
- 提供 pandas 读取 raw CSV 的示例代码

## 适用场景

- 跟踪哪些 AI 仓库正在 GitHub 上流行及上升的主题
- 分析 AI 相关仓库的语言与主题占比变化趋势
- 直接用 CSV 数据做自己的趋势分析

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L100: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-21"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-22 19 → 2026-12-21 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `74595932cfef` · [字段定义](../../DATASET.md)*
