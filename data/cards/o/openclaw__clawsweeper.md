# openclaw/clawsweeper

⭐ 2,012 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**OpenClaw 仓库的周检 review bot：扫描 issue/PR 并给出关闭建议**

面向 OpenClaw 系仓库运行的自动化评审机器人：按周调度扫描开放 issue 与 PR，结合链接上下文生成含决策、证据与建议评论的评审记录，经确定性安全门控后才执行关闭或评论；评审记录持久化到 Cloudflare Durable Object 与 R2，并提供只读仪表盘与 triage 页面。维护者可通过 @clawsweeper 命令请求评审、解释或停止处理，Codex 参与生成结构化决策包。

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

- 每周调度扫描 open issue/PR 并产出含证据的评审记录
- 确定性安全门控限制仅高置信场景可提议关闭
- Cloudflare Durable Object + R2 持久化与只读仪表盘
- @clawsweeper review/re-review/explain/stop 命令交互

## 适用场景

- 自动清理长期无人处理的仓库积压 issue/PR
- 为维护者过滤和分类 issue 打建议性标签
- 通过评论命令按需触发单项评审

## 场景标签

`代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L82: Apply and artifact replay also maintain Codex-authored decision packet JSON at
> L84: maintainer ruling. Codex supplies the exact question, rationale, options,

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2004 --> 2012
    line [2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2009, 2011, 2010, 2010]
```

2026-11-25 2,008 → 2026-12-24 2,010（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `bbae294948d5` · [字段定义](../../DATASET.md)*
