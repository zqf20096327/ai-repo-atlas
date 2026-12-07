# openclaw/clawsweeper

⭐ 2,006 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的周度巡检机器人：扫描 issue/PR 并提出关闭建议**

面向 OpenClaw 系列仓库的保守型 review bot：定时或事件驱动地扫描开放 issue 与 PR，生成含决策、证据、维护者评论草案与快照哈希的记录文件；仅在满足确定性安全门（如已在 main 实现、无法复现、重复、外部 PR 长期闲置等白名单情形）时提出关闭，apply 前重新校验实时 GitHub 状态。提供 @clawsweeper review/explain/stop 等评论命令、Cloudflare Durable Object/R2 状态存储、只读仪表盘，以及可选的 advisory 标签与 triage 页面。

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

- 每周定时与事件驱动的 issue/PR 审查，结果写入 records/ 记录文件
- 确定性安全门限定可关闭情形，维护者条目默认保持开放
- 每条目只同步一条可编辑的公开评论，附带隐藏裁决标记
- Cloudflare 控制面提供只读队列/发布/健康遥测与 triage 仪表盘

## 适用场景

- 为大型开源仓库自动化清理积压的旧 issue 与无效 PR
- 按好Issue/需复现等 advisory 标签筛选可接手的工作
- 用评论命令按需触发或停止对单个条目的自动审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L7: unchanged, high-confidence close proposals through deterministic safety gates.
> L25: Scheduled runs scan open issues and pull requests, while target repositories can

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2003 --> 2009
    line [2004, 2007, 2005, 2006, 2004, 2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2006]
```

2026-11-07 2,004 → 2026-12-07 2,006（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ad5f20c35d18` · [字段定义](../../DATASET.md)*
