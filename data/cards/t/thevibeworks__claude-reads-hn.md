# thevibeworks/claude-reads-hn

⭐ 18 · HTML · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/thevibeworks/claude-reads-hn) · [官网](https://thevibeworks.github.io/claude-reads-hn) · 个人维护

**让 Claude 每日 4 次读 Hacker News 并生成毒舌摘要的自动化项目**

基于 GitHub Actions 的定时流水线：cron 每日 4 次触发，抓取 HN 前 100 条故事及其评论与文章预览，由 Claude Code 读取内容后挑选 5 条撰写摘要，输出为 digests/ 下的 org 文件并重建 llms.txt 记忆索引与 GitHub Pages 静态站点，再通过 Bark/Telegram/Discord 推送。部署方式为 fork 仓库并配置 secrets（Claude Code OAuth token、GitHub App 凭据）。llms.txt 约 1000 条后需手动归档；Cloudflare Worker 触发器已停止派发，目前依赖 GitHub cron。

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

- 每日 4 次 cron 自动抓取 HN 故事、评论与文章并生成 AI 摘要
- llms.txt 作为记忆索引避免重复选题并提供历史覆盖记录
- 摘要提交至 Git 并渲染为 GitHub Pages 静态站点
- Bark/Telegram/Discord 三种可选推送渠道

## 适用场景

- 订阅 Telegram 频道获取 HN 的 AI 风格新闻摘要
- fork 后改造数据源，为其他论坛/社区生成定时摘要
- 研究 AI 对科技新闻长期观点的存档记录

## 场景标签

`工作流自动化` `AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L17: Claude wakes up 4x daily (01:00, 06:00, 11:00, 16:00 UTC; America/Los_Angeles: 17:00, 22:00, 03:00, 08:00 PST; in P
> L57: 9. Skill scripts regenerate `llms.txt` and the site (one page per edition under `e/`, the front page, the archive l
> L81: Every digest is committed to this repo and published to

## 星数曲线

```mermaid
xychart-beta
    title "thevibeworks/claude-reads-hn 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `70e1d1670757` · [字段定义](../../DATASET.md)*
