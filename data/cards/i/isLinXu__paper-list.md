# isLinXu/paper-list

⭐ 172 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**每日自动追踪整理 arXiv 最新论文的主题化清单**

Paper-List-DAILY 是一个自动化的 arXiv 论文追踪系统：GitHub Actions 每 8 小时轮询 Papers with Code API，为论文补充 arXiv 链接、翻译服务与代码仓库链接，生成 Markdown 清单并同时发布到 GitHub README 与 GitHub Pages 站点。覆盖 20+ 计算机视觉与 AI 主题，支持 config.yaml 自定义关键词过滤、月度归档、趋势图表与主题排名，另提供 `?view=agent` 紧凑阅读模式。面向研究者做论文追踪与浏览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每 8 小时自动抓取、分类并生成论文清单
- 覆盖 20+ 主题（检测、分割、扩散模型、LLM、具身智能等）
- 自动附加 arXiv PDF、翻译、alphaXiv 讨论与代码仓库链接
- 研究洞察仪表盘：日趋势、主题排名、高产出作者、代码覆盖率

## 适用场景

- 按主题每日追踪 arXiv 最新论文进展
- 查找某篇论文的开源代码实现或翻译版本
- 通过趋势图表了解各研究方向活跃度
- Fork 后自定义关键词建立自己的论文追踪清单

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  Automatically track & organize the latest arXiv papers by topic — updated daily via GitHub Actions
> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-05"]
    y-axis "stars" 165 --> 173
    line [168, 166, 170, 171, 172, 172]
```

2026-11-02 168 → 2026-12-05 172（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0b0786c08205` · [字段定义](../../DATASET.md)*
