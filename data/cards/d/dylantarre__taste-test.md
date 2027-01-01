# dylantarre/taste-test

⭐ 34 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dylantarre/taste-test) · [官网](https://dylantarre.github.io/taste-test/) · 个人维护

**给编码 agent 并排试跑多个设计技能的策展库**

从 160 个仓库收录并评审 165 个面向编码 agent 的设计技能（打分 2-5、锁定上游 commit），覆盖网页、动效、图表、Logo、终端 UI 等类别。使用时 agent 将用户需求写成 brief，路由器挑选约 6 个匹配技能，各自在独立 subagent 上并排生成设计，并附带一个无技能对照组；画廊支持盲选模式，选定后在用户项目中落地。运行 12 个方案约消耗 110 万-180 万 tokens；首用需下载约 124 MB 库文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 165 个技能来自 160 个仓库，逐个阅读评分（2-5 分）并固定上游 commit
- 路由器按 brief 挑选匹配技能并避免同作者/衍生作品重复
- 盲选画廊隐藏技能名，另有无技能对照组
- 路由可脱离 agent 独立运行：compare.py route/list/show

## 适用场景

- 为落地页或仪表盘同时生成多个设计方向再做盲选
- 为终端应用或演示文稿找合适的设计技能
- 在实施前比较不同设计风格技能的产出差异

## 场景标签

`提示工程` `编码 Agent` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L7: Design skills from Anthropic, OpenAI, Google, Vercel, HeyGen, GreenSock, Remotion, and LottieFiles sit next to ones 
> L150: Your agent writes one brief, routes it, runs the designs in parallel, adds its own, and opens the gallery. You pic

## 星数曲线

```mermaid
xychart-beta
    title "dylantarre/taste-test 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 16 --> 35
    line [17, 18, 26, 27, 31, 34, 34]
```

2026-12-24 17 → 2027-01-01 34（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f081ed0bea4f` · [字段定义](../../DATASET.md)*
