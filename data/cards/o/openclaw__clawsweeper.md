# openclaw/clawsweeper

⭐ 2,008 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的 Issue/PR 审查机器人：扫描积压并给出关闭建议**

面向 OpenClaw 系列仓库的自动化审查 bot：按周调度扫描开放的 issue 与 PR，也可通过 OIDC Worker 接收事件做单项即时审查；每项生成含决策、证据与维护者可见评论草稿的记录文件。关闭建议仅在确定性安全门槛通过时执行（如已在 main 实现、不可复现、重复/被取代、外部 PR 长期闲置等），维护者条目默认保持开放。状态存于 Cloudflare Durable Object/R2，提供实时 dashboard 与 @clawsweeper 评论命令。提交审查通道已于 2026 年 7 月退役。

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

- 定时与事件驱动的 issue/PR 审查，每项生成含证据与评论草稿的记录文件
- 关闭建议仅在确定性安全门槛（快照漂移、标签、维护者归属等）校验后执行
- 维护者可用 @clawsweeper review/re-review/explain/stop 评论命令
- Cloudflare Durable Object/R2 状态存储与只读实时 dashboard

## 适用场景

- 为大型开源仓库自动清理积压的 issue 与 PR
- 按安全门槛自动提交高置信度关闭建议并留存审计记录
- 维护者通过评论命令请求或停止某条目的自动审查

## 场景标签

`代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L28: `records/<repo-slug>/items/<number>.md` with the decision, evidence, proposed

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2003 --> 2009
    line [2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2008]
```

2026-11-15 2,004 → 2026-12-14 2,008（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fae58900b06d` · [字段定义](../../DATASET.md)*
