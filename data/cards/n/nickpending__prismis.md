# nickpending/prismis

⭐ 15 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nickpending/prismis) · [官网](https://prismis.io) · 个人维护

**本地优先的信息流订阅守护进程，用 AI 按个人兴趣分级内容**

以守护进程形式定期抓取 RSS、Reddit、YouTube、Hacker News 内容，读取全文、评论与字幕，将每条内容对照用户编写的 context.md 兴趣描述由 LLM 回答问题并归入 HIGH/MEDIUM/LOW，同一事件多来源会合并为单条故事并生成书面摘要。数据存于本地 SQLite，支持 👍/👎 投票影响来源权重、定时归档低优先级条目。提供 TUI、Web 简报、macOS 菜单栏应用与 CLI（含 REST API），状态为 Alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 context.md 的 LLM 兴趣评分与三级优先级分级
- 多来源同事件合并为故事并生成单条书面摘要
- TUI/Web/菜单栏/CLI/API 多端读取同一 SQLite 本地数据
- 提供 --json 输出与 Claude Code agent skill 集成

## 适用场景

- 把分散的订阅源收敛成一份每日优先级简报
- 在终端里按 HIGH/MEDIUM/LOW 过滤阅读
- 通过 CLI 脚本或 AI agent 检索和导出已抓取内容

## 场景标签

 · 领域:信息聚合/阅读工具

## 证据(README 行号)

> L3: Prismis reads your RSS feeds, subreddits, YouTube channels and Hacker News, scores every item
> L33: Hacker News); for a YouTube video it reads the description and transcript. Every item is asked yes/no
> L43: Everything is stored in SQLite on your machine. Item text is sent to the LLM provider you

## 星数曲线

```mermaid
xychart-beta
    title "nickpending/prismis 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `116fd65b479e` · [字段定义](../../DATASET.md)*
