# kydlikebtc/awesome-grokbot

⭐ 450 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/kydlikebtc/awesome-grokbot) · [官网](https://kydlikebtc.github.io/awesome-grokbot/) · 个人维护 · 中文 README

**Grok Bot 公开配置分享链接的双语核验目录**

该仓库不是 Grok Bot 本体，也不含安装程序或源码，而是公开 x.ai/bot 分享链接的索引目录：逐条检查链接状态（含 248 条失效链接隔离于 retired.json），每行标注来源目录，中英文双语并附带手写中文摘要；提供 schema 校验的 catalog.json、每日同步的 CI 定时任务，以及无需构建步骤的静态检索站点（八类筛选、URL 保留过滤条件）。使用者需自行安装 Grok Bot，并在导入前阅读安全清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4990 条 live 分享链接全部经状态检查，失效链接隔离到 retired.json
- 每行标注来源目录，2106 条附原始帖子链接，中文摘要逐行手写
- 提供 schema 校验的 catalog.json 与每日定时同步的 CI 任务
- 静态站点支持即时搜索、八类筛选、EN/中文切换、可分享过滤 URL

## 适用场景

- 想找现成 Grok Bot 配置并在 x.ai 上一键添加到自己的账号
- 按编码、邮件日历、调研、财务等类别筛选合适的 bot
- 引用目录数据时追溯每条条目的来源与状态

## 场景标签

`精选清单` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: > Grok Bot gives named AI teammates their own always-on cloud computer. This repo is not Grok Bot, not an installer
> L46: |📦 `catalog.json`|All 4990 live entries, schema-validated|

## 星数曲线

```mermaid
xychart-beta
    title "kydlikebtc/awesome-grokbot 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 435 --> 536
    line [511, 513, 514, 518, 522, 523, 526, 527, 528, 443, 444, 458, 445, 446, 448, 449, 450, 450]
```

2026-11-27 511 → 2026-12-26 450（-61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c7746a06aecc` · [字段定义](../../DATASET.md)*
