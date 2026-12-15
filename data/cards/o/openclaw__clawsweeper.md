# openclaw/clawsweeper

⭐ 2,008 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的 issue/PR 定时审查机器人，提出关闭建议**

面向 OpenClaw 系仓库的保守型审查机器人：按周定时扫描开放的 issue 与 PR，也可经 OIDC Worker 接收事件做单条低延迟审查；每条审查生成含决策、证据与维护者评论草稿的记录文件，并为每条目同步一条可原位编辑的公开评论。关闭建议仅在确定性安全门通过后执行（已实现、不可复现、重复/被取代等类别），Apply 模式会重取 GitHub 实时状态并校验标签、作者身份与快照漂移。基础设施依赖 Cloudflare Durable Object、R2 与 GitHub App webhook。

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

- 定时+事件驱动的 issue/PR 审查，每条目生成带证据与快照哈希的持久化记录
- 确定性安全门：仅对明确类别提出关闭建议，Apply 前重取实时状态校验
- 同步单一标记评论并原位编辑，避免重复评论
- Cloudflare Worker 控制面板提供只读队列与健康遥测，及 /triage、/pr-proof-triage 页面

## 适用场景

- 自动梳理长期积压的 issue/PR 待审查清单
- 为维护者生成带证据的关闭建议并打顾问性标签
- 为外部 PR 管理真实行为证明与闲置超期策略

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L113: ClawSweeper may propose a close only when the item is clearly one of these:

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 16 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 2004 --> 2009
    line [2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2008]
```

2026-11-16 2,005 → 2026-12-15 2,008（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `821c7e44062f` · [字段定义](../../DATASET.md)*
