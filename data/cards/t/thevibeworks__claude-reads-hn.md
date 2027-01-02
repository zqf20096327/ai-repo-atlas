# thevibeworks/claude-reads-hn

⭐ 18 · HTML · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/thevibeworks/claude-reads-hn) · [官网](https://thevibeworks.github.io/claude-reads-hn) · 组织维护

**用 Claude 每日 4 次读 Hacker News 并生成辣评摘要**

基于 GitHub Actions cron 的自动化流水线：每日 4 次（01/06/11/16 UTC）由 Claude Code 抓取 Hacker News 前 100 条故事、评论与文章正文，筛选 5 条撰写摘要，输出为 JSON 后由无 AI 的第二任务转换为 org 文件并重建 llms.txt 记忆索引与 GitHub Pages 静态站点。摘要提交回仓库，并通过 Bark、Telegram、Discord 推送通知。附带目的之一是利用 Claude Code 5 小时配额重置定时器。需要配置 OAuth token 与 GitHub App 等密钥，fork 后启用 Actions 即可运行。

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

- 每日 4 次 cron 触发，读取 HN 故事、评论与文章正文后生成摘要
- llms.txt 记忆索引避免重复报道并记录历史覆盖
- 摘要以 JSON 中间格式交付，发布与站点重建由无 AI 任务完成
- 通知渠道支持 Bark / Telegram / Discord，未配置的渠道自动跳过

## 适用场景

- 自动追更 Hacker News 热点并获得 AI 视角的摘要
- fork 后改造为抓取其他论坛/Reddit 内容的同架构机器人
- 定时消耗并复用 Claude Code 配额窗口

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Claude wakes up 4x daily (01:00, 06:00, 11:00, 16:00 UTC; America/Los_Angeles: 17:00, 22:00, 03:00, 08:00 PST; in P
> L49: 1. GitHub Actions cron fires 4x daily
> L57: 9. A second job, with no AI in it, checks the JSON, converts it to `digests/YYYY/MM/DD-HHMM.org`, and rebuilds `llm

## 星数曲线

```mermaid
xychart-beta
    title "thevibeworks/claude-reads-hn 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c8b188487299` · [字段定义](../../DATASET.md)*
