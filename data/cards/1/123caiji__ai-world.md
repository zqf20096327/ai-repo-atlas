# 123caiji/ai-world

⭐ 4 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/123caiji/ai-world) · [官网](https://123caiji.github.io/ai-world/) · 个人维护 · 中文 README

**面向 AI 从业者的实时情报站：聚合多源新闻/论文/涨星，附核验证据**

仅用 GitHub Actions 运行的 AI 情报聚合仓库：每 165 分钟通过自愈链（workflow_dispatch 自续队列 + 每小时看门狗）从 61 个公开数据源采集新闻、arXiv 论文、Hugging Face 模型趋势、GitHub 新仓库/涨星/Release、DSH 插件索引 diff 等，生成静态站推到 GitHub Pages 并输出 RSS、feed.json、digest.md。每条情报带 evidence 字段（抓取端点、时间、HTTP 状态、响应定位）。无需服务器与第三方 API key；Bluesky/Reddit 源需配置凭据才启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 61 个公开数据源并发采集，每条情报带可核验 evidence 字段
- GitHub Actions 自愈链定时机制，无需服务器与第三方 API key
- 输出静态站、RSS 2.0、feed.json（每条 16 字段）与 digest.md
- watchlist.json 配置关注项，star 快照自算涨星 delta

## 适用场景

- 每天扫一眼 AI 领域新闻、论文与 GitHub 开源动态
- 需要可核验出处的 AI 情报追踪
- 订阅 RSS 获取热度前 40 条 AI 情报
- 本地跑采集脚本监控自己关心的仓库与话题

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: 一个**只用 GitHub Actions 就能跑**的 AI 情报雷达。没有服务器、没有第三方 API key、没有付费数据源，全部来自公开接口。
> L17: 1. **抓情报** —— 61 个数据源并发采集（中英新闻、官方博客、arXiv 多分区、Hugging Face 论文/模型/数据集/Space 趋势、GitHub 每日趋势、Hacker News / Show HN / L
> L22: 和别人的「AI 新闻聚合」不同，这里**每一条都能当场验证**：打开任意条目的「证据」，就能看到它是从哪个端点、什么时候、什么 HTTP 状态下抓来的。

## 星数曲线

```mermaid
xychart-beta
    title "123caiji/ai-world 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-13 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a7434c03faff` · [字段定义](../../DATASET.md)*
