# isLinXu/paper-list

⭐ 176 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/isLinXu/paper-list) · [官网](https://islinxu.github.io/paper-list/) · 个人维护 · 中文 README

**面向研究者的每日自动更新的 arXiv 论文分类清单**

通过 GitHub Actions 每 8 小时抓取 Papers with Code API，为 20+ 个计算机视觉与 AI 主题（检测、分割、扩散模型、LLM、具身智能等）自动生成分类论文清单，补充 arXiv 链接、翻译与代码仓库链接，输出 GitHub README 与 GitHub Pages 两种形式，并附带趋势图表、主题排名、高产出作者与代码覆盖率的分析面板。依赖 Python 3.10+，关键词与输出路径可通过 config.yaml 配置，支持 fork 后自建。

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

- GitHub Actions 每 8 小时自动抓取并按主题分类更新
- 自动附加 arXiv PDF、翻译、讨论与代码仓库链接
- 提供趋势图、主题排名、作者排名与代码覆盖率分析
- 支持 ?view=agent 的紧凑阅读模式与多语言翻译链接

## 适用场景

- 每天跟进计算机视觉各方向的最新 arXiv 论文
- 按主题浏览历史论文并查看月度归档
- fork 后配置自己的关键词定制追踪清单
- 查看某研究方向的活跃趋势与开源代码覆盖率

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  Automatically track & organize the latest arXiv papers by topic — updated daily via GitHub Actions
> L15: **Paper-List-DAILY** is an automated arXiv paper tracking system that fetches, categorizes, and organizes the lates

## 星数曲线

```mermaid
xychart-beta
    title "isLinXu/paper-list 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-26"]
    y-axis "stars" 170 --> 176
    line [171, 172, 173, 174, 175, 175]
```

2026-11-27 171 → 2026-12-26 175（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cf66455d0f49` · [字段定义](../../DATASET.md)*
