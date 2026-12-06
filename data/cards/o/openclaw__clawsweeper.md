# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**扫描 OpenClaw 仓库 issue/PR 并提出关闭建议的审查机器人**

面向 OpenClaw 系列仓库的自动化审查机器人：按计划（每周/高频调度）扫描开放的 issue 与 PR，生成含决策、证据、建议评论与 GitHub 快照哈希的审查报告，并对高置信度关闭建议执行带多重安全门（标签、维护者身份、快照漂移、仓库画像规则）的 apply 操作。每次审查通过带标记的单一公开评论原地同步，支持 @clawsweeper review/explain/stop 等命令触发，状态存储于 Cloudflare Durable Object 与 R2，并提供只读仪表盘。维护者条目默认保留开启，仅限明确的关闭条件清单。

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

- 定时与事件驱动（OIDC Worker 接入）两种审查通道，报告含决策与证据
- 确定性安全门控制关闭操作，维护者条目默认保留
- 标签投影（复现状态、good first issue 等）仅作维护者过滤建议
- Cloudflare Durable Object/R2 状态存储与只读仪表盘

## 适用场景

- 自动整理长期堆积的 issue/PR 待关闭项
- 为维护者筛选可修复的小 bug 与缺失信息的 issue
- 审查外部 PR 是否提供真实行为证明并按策略处理

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L28: `records/<repo-slug>/items/<number>.md` with the decision, evidence, proposed

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2003 --> 2009
    line [2004, 2007, 2005, 2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006]
```

2026-11-06 2,004 → 2026-12-06 2,006（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `606744d832e9` · [字段定义](../../DATASET.md)*
