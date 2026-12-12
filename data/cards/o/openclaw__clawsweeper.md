# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的保守型 issue/PR 评审机器人，给出关闭建议**

面向 OpenClaw 系仓库的自动化积压评审机器人：按周定时扫描开放 issue 与 PR，也可经 OIDC 事件通道做单项即时评审；每项生成含决策、证据、维护者评论与快照哈希的报告记录，同步一条可编辑的公开评审评论，并把结论投射为咨询性 GitHub 标签。仅当命中明确规则（已在 main 实现、不可复现、重复、过期等）时提出关闭建议，apply 前经确定性安全门校验；修复/自动合并类命令已退役。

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

- 定时扫描+事件驱动的 issue/PR 评审，报告含证据与快照哈希
- 仅在高置信场景提出关闭建议，apply 前多重安全门校验
- 每项维护单一可编辑评论与咨询性标签，不直接触发修复/合并
- Cloudflare Durable Object/R2 存储评审记录与只读仪表盘

## 适用场景

- 让机器人定期评审开源仓库积压的 issue 与 PR
- 通过 @clawsweeper review 请求对单项做只读评审
- 用咨询性标签在项目视图中筛选可关闭/待补信息条目

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L25: Scheduled runs scan open issues and pull requests, while target repositories can
> L57: decision. Reviews also persist a typed, proposal-only root-cause assessment with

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6149562eb426` · [字段定义](../../DATASET.md)*
