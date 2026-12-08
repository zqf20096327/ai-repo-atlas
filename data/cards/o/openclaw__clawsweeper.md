# openclaw/clawsweeper

⭐ 2,005 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的 issue/PR 审查机器人：每周扫描并给出关闭建议**

面向 OpenClaw 组织仓库的保守型审查机器人：按调度（活跃项每小时、陈旧项降频）扫描开放的 issue 与 PR，生成带决策、证据与拟发布评论的报告，经确定性安全门槛后才执行关闭动作。每个条目只同步一条可编辑的公共评论，并维护持久化记录与 Cloudflare Durable Object/R2 状态存储。限制：仅允许在明确的白名单类别（已实现、不可复现、重复、超期失活等）提出关闭；维护者条目默认保留；仅提供 GitHub 机器人形态运行。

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

- 定时+事件驱动的 issue/PR 审查，输出带证据与 GitHub 快照哈希的报告
- 确定性安全门槛决定是否提出关闭，限制在 11 类明确情形
- 每条目一条标记评论原地编辑，避免重复评论
- Cloudflare Worker 控制面板提供只读队列与发布遥测

## 适用场景

- 自动化清理积压的 issue 与 PR 审查
- 给维护者生成可过滤的 advisory 标签做分诊
- 对外部长期失活 PR 做有凭据的关闭建议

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2003 --> 2009
    line [2007, 2005, 2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2006]
```

2026-11-08 2,007 → 2026-12-08 2,006（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `770a49b040c5` · [字段定义](../../DATASET.md)*
