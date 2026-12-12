# openclaw/clawsweeper

⭐ 2,008 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**面向 OpenClaw 仓库的保守型 issue/PR 审阅机器人：提出可关单建议**

ClawSweeper 是针对 OpenClaw 组织仓库的 GitHub 审阅机器人：按周调度扫描开放的 issue 与 PR，也可通过 OIDC Worker 事件触发单项审阅；每次审阅写入带决策、证据与评论草稿的报告文件，并同步每条目单一可编辑的公开评论。只有满足明确关闭标准（已在 main 实现、不可复现、重复、低信号 PR 等）才会提出关单建议，apply 阶段还要经过标签、维护者身份、快照漂移等多重安全门校验。状态存储于 Cloudflare Durable Object 与 R2，提供维护者评论命令与只读仪表盘。部署依赖 npm 工作流与 Cloudflare 控制面。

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

- 按周调度扫描开放 issue/PR，支持事件触发单项审阅
- 确定性安全门：关单仅在清单内高置信场景且通过 apply 校验后执行
- 每条目单一标记评论原地编辑，附带隐藏归属标记
- 维护者评论命令 review/re-review/explain/stop

## 适用场景

- 为活跃开源仓库持续清理积压的过期与重复 issue/PR
- 维护者通过仪表盘过滤和查看建议标签分诊问题
- 审阅外部 PR 是否提供了真实行为证明

## 场景标签

`工作流自动化` `代码审查` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L113: ClawSweeper may propose a close only when the item is clearly one of these:

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 17 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2003 --> 2009
    line [2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2006]
```

2026-11-13 2,006 → 2026-12-12 2,006（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `eda3619b8bc1` · [字段定义](../../DATASET.md)*
