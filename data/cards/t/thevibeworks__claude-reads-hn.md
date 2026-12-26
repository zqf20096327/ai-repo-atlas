# thevibeworks/claude-reads-hn

⭐ 18 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/thevibeworks/claude-reads-hn) · [官网](https://thevibeworks.github.io/claude-reads-hn) · 组织维护

**用 Claude 每日 4 次自动生成 Hacker News 摘要的 GitHub Actions 项目**

该项目通过 GitHub Actions 定时任务，在每天 4 个 UTC 时段触发：抓取 Hacker News 前 100 条故事、评论及文章预览，去重后由 Claude（Claude Code）阅读内容并生成带点评的摘要，写入本仓库 digests/ 目录并重建 llms.txt 记忆索引与静态站点，经 GitHub Pages 发布，同时推送 Bark/Telegram/Discord 通知。部署方式为 fork 仓库并配置 Claude Code OAuth token、GitHub App 等密钥。README 明确说明由 Claude Code 的 5 小时配额重置机制驱动每日 4 次的调度设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每天 4 次 cron 触发，读取 HN 故事、评论与文章后由 Claude 生成摘要
- llms.txt 记忆索引避免重复选题，Git 提交形成永久存档
- 摘要发布到 GitHub Pages 静态站点，支持 Bark/Telegram/Discord 推送
- Fork 仓库配置密钥即可运行，无需本地环境

## 适用场景

- 自动跟踪 Hacker News 热点并收到摘要推送
- 为其他论坛/订阅源 fork 改造同样的自动摘要流水线
- 查阅 AI 对 2025 年科技新闻观点的时间序列存档

## 场景标签

`编码 Agent` `工作流自动化` `网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L17: Claude wakes up 4x daily (01:00, 06:00, 11:00, 16:00 UTC; America/Los_Angeles: 17:00, 22:00, 03:00, 08:00 PST; in P
> L56: 8. Claude writes digest JSON, converts to `digests/YYYY/MM/DD-HHMM.org` via skill scripts

## 星数曲线

```mermaid
xychart-beta
    title "thevibeworks/claude-reads-hn 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b2f66e681e5b` · [字段定义](../../DATASET.md)*
