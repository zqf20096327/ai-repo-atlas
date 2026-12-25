# nejib1/Free-LLM

⭐ 1,449 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**开发者免费 LLM API 清单：85 家供应商、490+ 免费模型每日核验**

以清单形式追踪提供免费额度的 LLM API 供应商：每条记录标注是否需要信用卡/手机号/邮箱、速率限制与可用模型，数据每晚从 free-llm.com 数据库重建并每日核验，变更历史记录免费额度的新增与终止。附带 Free-LLM Router：本地运行的路由程序，把多个免费 key 汇聚为一个 OpenAI/Anthropic 兼容端点，quota 用尽时自动切换下一家。提供 JSON 数据源、15 个框架的 starter 与 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 家供应商与 490+ 免费模型的每日核验清单，含卡片/手机号要求与速率限制
- Free-LLM Router 提供本地 OpenAI/Anthropic 兼容端点与 failover
- 整库数据以 JSON feed 发布，附 15 个框架 starter 与 Agent Skill
- 免费额度变更日志与每日状态检查（STATUS.md）

## 适用场景

- 找一家不需要信用卡的免费 LLM API 来跑原型
- 把 Claude Code/Cursor 等编码工具接到免费模型上
- 聚合多个免费 key 避免单家供应商限流

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L25: - 🔎 **Find**: which providers give free access, to which models, with what limits
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1084 --> 1482
    line [1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439, 1449]
```

2026-11-26 1,117 → 2026-12-25 1,449（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5ccaa56b353a` · [字段定义](../../DATASET.md)*
