# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**AI 审查机器人：定期扫描 issue/PR 并提出可关闭项与理由**

面向 OpenClaw 系仓库的自动化审查机器人：按计划扫描开放 issue 与 PR，生成含决策、证据、建议评论与 GitHub 快照哈希的审查记录，并同步为每条目一条可就地编辑的公开评论。仅在实现、不可复现、重复/被取代、外部 PR 长期搁置等高置信场景下提出关闭建议，apply 前重取 GitHub 实时状态并经多项确定性安全门校验；维护者可用 @clawsweeper 命令触发审查、解释或停止。状态存储于 Cloudflare Durable Object 与 R2，提供只读仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周定时扫描 issue/PR 并生成含证据的审查记录
- 多条确定性安全门约束的关闭建议，维护者条目默认保持开放
- @clawsweeper review/re-review/explain/stop 评论命令
- Cloudflare Durable Object/R2 状态存储与只读仪表盘

## 适用场景

- 自动审查积压的 issue 与 PR 并给出关闭理由
- 维护者用评论命令按需触发单项审查或说明
- 通过仪表盘查看审查队列与通知状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L113: ClawSweeper may propose a close only when the item is clearly one of these:

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 2003 --> 2009
    line [2005, 2004, 2007, 2005, 2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2006]
```

2026-11-01 2,005 → 2026-12-04 2,006（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `68151b003bb2` · [字段定义](../../DATASET.md)*
