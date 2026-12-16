# openclaw/clawsweeper

⭐ 2,008 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/openclaw/clawsweeper) · [官网](https://clawsweeper.bot) · 组织维护

**扫描 OpenClaw 仓库 issue/PR 并提出关闭建议的审查机器人**

面向 OpenClaw 系列仓库的定时审查机器人：每周扫描开放的 issue 与 PR，生成含决策、证据、建议评论与运行时元数据的记录文件，并经确定性安全门控后对高置信度项执行关闭。审查提示纳入关联 issue/PR、已有报告与可选实时搜索上下文；每次仅同步一条可编辑的公开评论。提供 @clawsweeper 命令行指令、护栏规则（如 60 天陈旧项、30+ 天弃置 PR）与 Cloudflare 上的只读仪表盘。仅面向 OpenClaw 及配置的仓库 profiles 使用。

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

- 定时与事件驱动的 issue/PR 审查，每周运行并写入 records/ 决策记录
- 确定性安全门控：仅在实现的、不可复现、重复/被取代等白名单情形提议关闭
- @clawsweeper review/re-review/explain/stop 四条评论命令
- Cloudflare Durable Object + R2 状态存储与只读仪表盘

## 适用场景

- 让 OpenClaw 仓库的 issue/PR backlog 保持定期审查
- 按护栏规则自动提议关闭已实现或重复的 issue
- 维护者通过 /triage 页面按顾问标签过滤项目

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ClawSweeper is the conservative review bot for OpenClaw repositories. It keeps
> L6: the backlog reviewed, keeps maintainer-visible GitHub comments tidy, and applies
> L7: unchanged, high-confidence close proposals through deterministic safety gates.

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/clawsweeper 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 2004 --> 2009
    line [2005, 2006, 2007, 2008, 2007, 2008, 2007, 2006, 2007, 2006, 2005, 2006, 2005, 2006, 2008, 2008]
```

2026-11-17 2,005 → 2026-12-16 2,008（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `187882167f0b` · [字段定义](../../DATASET.md)*
