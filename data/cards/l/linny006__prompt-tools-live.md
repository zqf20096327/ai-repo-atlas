# linny006/prompt-tools-live

⭐ 13 · Python · 推送 2026-11-02 · [GitHub](https://github.com/linny006/prompt-tools-live) · [官网](https://github.com/linny006?utm_source=github&utm_medium=about&utm_campaign=prompt-tools-live) · 个人维护

**每15分钟自动更新的提示词工程工具与库追踪清单**

由 GitHub Actions 定时任务驱动的自动更新目录：每 15 分钟调用 GitHub Search API 抓取最新的提示词工程工具、库与提示词仓库，与 data/items.json 快照做差分后重写 README 中的条目表格并在有变化时自动提交。收录条目含名称、星数、语言、更新时间与描述，支持英/中/日/韩/西/葡多语言 README，同一维护者还维护十余个同类 live tracker。本身不做安装包分发，仅提供清单与 tracker.py 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每 15 分钟自动抓取并差分更新目录
- 条目表格由脚本自动重写，每次提交对应上游真实变化
- 提供 tracker.py 实现与纯公开数据源（GitHub Search API）机制说明
- 同一机制派生十余个不同主题的 live tracker（MCP、RAG、Cursor rules 等）

## 适用场景

- 持续跟踪提示词工程领域新出现的工具与仓库
- 为选型调研获取带星数与描述的即时目录
- 参考其 GitHub Actions 自动更新清单的实现方式

## 场景标签

`精选清单` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Live-updating tracker of prompt engineering tools, libraries, and techniques — refreshed every 15 minutes
> L16: Automatically discovers and ranks the newest prompt engineering tools, libraries, and notable prompt repos across G
> L18: This list is **auto-updated every 15 minutes** by a GitHub Actions cron.

## 星数曲线

```mermaid
xychart-beta
    title "linny006/prompt-tools-live 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e87a5454ae31` · [字段定义](../../DATASET.md)*
