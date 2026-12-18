# isLinXu/paper-list

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护

**为 CV/AI 研究者自动追踪并按主题归类 arXiv 论文**

一个自动化 arXiv 论文追踪系统：每 8 小时由 GitHub Actions 调用 Papers with Code API 拉取最新论文，补充 arXiv 链接、翻译服务、代码仓库等元数据后生成 Markdown 列表，同时输出 GitHub README 与 Jekyll 驱动的 GitHub Pages 双端页面。覆盖 20+ 计算机视觉与 AI 主题（从目标检测到扩散模型、LLM、具身智能），附带趋势图表、主题排名、高产量作者与代码覆盖率的分析面板，关键词过滤可通过 config.yaml 自定义。论文数据来自 arXiv 与 Papers with Code。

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

- 每 8 小时经 GitHub Actions 自动抓取与更新，零人工干预
- 覆盖 20+ CV/AI 研究主题并按月归档
- 自动附加 arXiv PDF、翻译、阅读、alphaXiv 讨论与代码链接
- 提供趋势图表、主题排名、Top 作者与代码覆盖率分析面板

## 适用场景

- 每天快速浏览自己研究方向的最新 arXiv 论文
- 按月份档案回溯某主题的历史论文
- 查看各研究方向的活跃度趋势与开源代码覆盖率
- Fork 后自定义关键词过滤，追踪个性化主题列表

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates
> L17: Every day, GitHub Actions automatically polls the Papers with Code API, enriches paper metadata with arXiv links, t

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 169 --> 176
    line [170, 171, 172, 173, 174, 175, 175]
```

2026-11-19 170 → 2026-12-18 175（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6e4cdd969424` · [字段定义](../../DATASET.md)*
