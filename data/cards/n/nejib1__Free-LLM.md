# nejib1/Free-LLM

⭐ 1,456 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 供应商清单与本地路由：找免费模型和 key**

追踪 85 家提供免费 LLM API 的供应商与 490+ 免费模型的数据仓库，表格每晚从 free-llm.com 数据库重建，逐家核对定价页与文档，每日测试可用性并记录免费额度变更。收录注册门槛（是否要卡/手机/邮箱）、速率限制、按模型归类；附带 Free-LLM Router，在本地聚合多把免费 key 暴露为单个 OpenAI/Anthropic 兼容端点并做故障切换，提供 JSON 数据源与 Agent Skill。面向寻找免费模型接入途径的开发者。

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

- 85 家供应商、490+ 免费模型，标注注册门槛与速率限制
- 每晚从数据库重建表格并每日实测供应商可用性
- Free-LLM Router 聚合免费 key，暴露 OpenAI/Anthropic 兼容端点并故障切换
- 提供 JSON 数据集、15 个框架接入示例与 Agent Skill

## 适用场景

- 给个人项目找无需信用卡的免费 LLM API 和配额
- 把多家的免费额度聚合到一个端点给编码代理用
- 跟踪免费额度变动，及时更换失效的供应商

## 场景标签

`模型网关` `编码 Agent` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L21:  free-llm.com: every free LLM API with limits, card status and a daily live check
> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1112 --> 1487
    line [1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439, 1449, 1456]
```

2026-11-27 1,143 → 2026-12-26 1,456（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `17f3c7f5accf` · [字段定义](../../DATASET.md)*
