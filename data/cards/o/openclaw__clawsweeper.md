# openclaw/clawsweeper

⭐ 2,011 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的 AI 审查机器人：每周扫描 issue/PR 并给出关闭建议**

面向 OpenClaw 系列仓库的保守型审查机器人，定时与事件驱动地扫描开放的 issue 和 PR，生成含判定、证据与维护者评论草稿的持久化审查记录，同步单一可编辑的公开评论。关闭操作需通过确定性安全门（标签、维护者署名、快照漂移、仓库规则等多重校验），仅在明确的白名单场景下提议关闭。支持维护者评论命令（review/explain/stop）、咨询性标签投影，状态存储于 Cloudflare Durable Object 与 R2，另有实时仪表盘。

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

- 定时+事件驱动的 issue/PR 审查，输出含证据与决策包的结构化记录
- 确定性安全门：apply 前重取 GitHub 状态并校验标签、署名、漂移与仓库规则
- 仅白名单场景可提议关闭（已实现/不可复现/重复/废弃等 11 类）
- Cloudflare Durable Object + R2 状态存储与实时仪表盘

## 适用场景

- 大型开源仓库的 issue/PR 积压定期分类与关闭建议
- 维护者通过 @clawsweeper 命令触发单项复审或获取结论摘要
- 为 issue 打咨询性标签便于项目视图筛选

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L113: ClawSweeper may propose a close only when the item is clearly one of these:

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2004 --> 2012
    line [2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2009, 2011, 2011]
```

2026-11-23 2,007 → 2026-12-22 2,011（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2962dfce477e` · [字段定义](../../DATASET.md)*
