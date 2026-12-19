# nejib1/Free-LLM

⭐ 1,358 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**给开发者找免费 LLM API 的目录+本地聚合路由**

追踪 83 家提供商的 480+ 免费模型：每晚从数据库重建表格，标注每家的注册要求（是否需信用卡/手机号）、速率限制与可用模型，每日验证并记录免费额度变动日志。附带 Free-LLM Router：本地运行的服务，把多个免费 key 聚合在一个 OpenAI/Anthropic 兼容地址后，配额耗尽自动切换下一个提供商；提供 Claude Code/Codex/Cursor/OpenCode 的配置指南、15 个框架的接入示例、JSON 数据源与 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83 家免费 API 提供商、480+ 免费模型的目录，每日验证、夜间同步
- 每条标注注册门槛（无卡/邮箱/手机号）与速率限制
- Free-LLM Router 单一 OpenAI/Anthropic 兼容端点，自动 failover
- JSON 数据源 + Agent Skill + 15 个框架接入示例

## 适用场景

- 给项目或编码 agent 找当天仍可用的免费模型与 key
- 把多个免费额度聚合成一个端点给 Claude Code 用
- 在一个免费提供商限流时切换到同模型的其他提供商

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L22: - 🔎 **Find**: which providers give free access, to which models, with what limits
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1039 --> 1387
    line [1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358]
```

2026-11-20 1,068 → 2026-12-19 1,358（+290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `62fa8cf36e1f` · [字段定义](../../DATASET.md)*
