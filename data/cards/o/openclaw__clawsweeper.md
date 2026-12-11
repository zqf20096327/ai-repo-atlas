# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**面向 OpenClaw 仓库的 issue/PR 审阅机器人，提出关闭建议**

ClawSweeper 是面向 OpenClaw 系仓库的审阅机器人，定期扫描开放的 issue 和 pull request，生成包含决策、证据和建议维护者评论的记录文件，并对高置信度的关闭提议应用确定性安全门槛。审阅仅在符合白名单情形（已实现、不可复现、重复、过期、低信号等）时提议关闭；维护者可通过 @clawsweeper 评论命令请求审阅或停止处理。状态存储于 Cloudflare Durable Object 与 R2，并提供只读仪表盘与分类页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时与事件驱动的 issue/PR 审阅，每项生成持久化审阅记录
- 确定性安全门槛下应用高置信度关闭提议
- @clawsweeper review/re-review/explain/stop 评论命令
- 基于 Cloudflare 的控制平面与只读在线仪表盘

## 适用场景

- 自动审阅仓库积压的 issue 与 PR 并建议可关闭项
- 为维护者生成带证据的关闭理由与分类标签
- 通过评论命令按需触发单个条目的审阅

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2003 --> 2009
    line [2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2006]
```

2026-11-12 2,006 → 2026-12-11 2,006（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `0b6da35799d2` · [字段定义](../../DATASET.md)*
