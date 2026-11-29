# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的周检 review bot：扫描 issue/PR 并提出关闭建议**

面向 OpenClaw 系仓库的保守型自动审查机器人：定时扫描开放 issue 与 PR，生成带证据、决策与维护者评论草稿的审查记录，并通过确定性安全门控仅对高置信度项执行关闭。每项维护单条可编辑的标记评论而非重复发帖；输出顾问性标签（复现状态、缺信息、good first issue 等）供维护者过滤；维护者可通过 @clawsweeper review/re-review/explain/stop 命令交互。状态存于 Cloudflare Durable Object/R2，提供实时仪表盘；Commit review 通道已于 2026 年 7 月退役。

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

- 定时+事件驱动的 issue/PR 审查，输出带证据与快照哈希的持久化记录
- 确定性安全门控：仅在 10 类明确情形下提出关闭建议
- 维护者评论命令（review/re-review/explain/stop）与权限路由
- Cloudflare Durable Object/R2 状态存储与实时仪表盘

## 适用场景

- 维护者每周清理积压 issue/PR 的关闭建议
- 给仓库 issue 打顾问性标签便于分诊过滤
- 外部贡献者请求对自己的 PR 做只读审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L27: one-item reviews. Each review writes
> L82: Apply and artifact replay also maintain Codex-authored decision packet JSON at

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2002 --> 2009
    line [2003, 2006, 2004, 2005, 2004, 2007, 2005, 2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2006]
```

2026-10-27 2,003 → 2026-11-29 2,006（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d117663be620` · [字段定义](../../DATASET.md)*
