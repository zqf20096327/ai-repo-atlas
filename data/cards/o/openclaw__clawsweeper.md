# openclaw/clawsweeper

⭐ 2,019 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**为 OpenClaw 仓库审查 issue/PR 并给出关闭建议的机器人**

面向 OpenClaw 系列仓库的保守型审查机器人：定时扫描开放的 issue 与 PR，事件触发时可做单项低延迟审查，为每条记录生成含决策、证据与建议评论的报告。关闭提案需通过确定性安全门控（标签、维护者身份、快照漂移、仓库规则等检查），仅对明确列出的关闭理由执行 apply。维护者可用 @clawsweeper 评论命令请求审查、重审、解释或停止；提供只读仪表盘与 triage 页面。仅服务于 OpenClaw/* 仓库，非通用工具。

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

- 定时与事件驱动两种审查通道，报告含决策、证据与 GitHub 快照哈希
- 每条目同步单个可原地编辑的公开审查评论，避免重复发布
- 确定性安全门控与仓库配置文件限制 apply 行为
- @clawsweeper review/re-review/explain/stop 评论命令

## 适用场景

- 每周自动审查仓库积压的 issue 与 PR 并建议可关闭项
- 维护者通过评论命令请求单项审查或解释
- 用咨询性标签筛选当前可修复、缺信息或需安全评审的 issue

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L113: ClawSweeper may propose a close only when the item is clearly one of these:
> L231: - review lane: scheduled and event-driven issue/PR reviews, durable reports, and

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2004 --> 2020
    line [2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2009, 2011, 2010, 2012, 2019]
```

2026-11-27 2,007 → 2026-12-26 2,019（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `866c49833771` · [字段定义](../../DATASET.md)*
