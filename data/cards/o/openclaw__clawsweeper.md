# openclaw/clawsweeper

⭐ 2,030 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**为 OpenClaw 仓库扫描 issue/PR 并提出关闭建议的 AI 审查机器人**

ClawSweeper 是面向 OpenClaw 系列 GitHub 仓库的保守型审查机器人：按周定时及事件驱动扫描开放的 issue 与 PR，生成含决策、证据和建议维护者评论的持久化审查记录，并将结果同步到每项一条的公开评论。关闭操作仅在命中明确规则（已在 main 实现、无法复现、重复/被取代、外部 PR 长期停滞等）且通过确定性安全门禁后执行。维护者可通过 @clawsweeper 命令请求审查、解释或停止处理；另提供 Cloudflare 上的只读仪表盘与分类页面。定位是仓库维护者与贡献者的 backlog 管理工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时与事件驱动扫描 issue/PR，输出含证据与快照哈希的持久化审查记录
- 确定性安全门禁：仅在实现已合入、无法复现、重复等高置信场景提议关闭
- @clawsweeper review/re-review/explain/stop 评论命令交互
- Cloudflare Durable Object/R2 存储状态并提供只读仪表盘

## 适用场景

- 为活跃开源仓库自动分诊积压的 issue 与 PR
- 识别已在 main 分支实现或无法复现的可关闭项
- 通过分类标签筛选 good first issue、缺信息等条目

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L57: decision. Reviews also persist a typed, proposal-only root-cause assessment with
> L231: - review lane: scheduled and event-driven issue/PR reviews, durable reports, and

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2003 --> 2029
    line [2006, 2005, 2006, 2005, 2006, 2008, 2009, 2011, 2010, 2012, 2019, 2021, 2022, 2024, 2027, 2027]
```

2026-12-04 2,006 → 2027-01-02 2,027（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d3b96875a743` · [字段定义](../../DATASET.md)*
