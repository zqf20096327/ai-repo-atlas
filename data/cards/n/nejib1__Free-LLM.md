# nejib1/Free-LLM

⭐ 1,341 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**面向开发者：免费 LLM API 目录与免费额度路由器**

每日重建的免费 LLM API 清单：收录 82 家免费 API 提供方、470+ 免费模型，标注各家是否需要信用卡/手机号/邮箱及速率限制，每晚从 free-llm.com 数据库同步并每日测试可用性。附带 Free-LLM Router：在本机暴露一个 OpenAI/Anthropic 兼容端点，聚合多个免费 key 并做故障切换；另提供 JSON 数据源、Claude 等 agent 的 Agent Skill、15 个框架的接入示例与 10 个单文件示例应用。限制：免费条目随提供方政策频繁变动。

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

- 82 家提供方、470+ 免费模型的目录，标注注册要求与速率限制
- 每日重建数据并每日测试提供方可用性（STATUS.md / status 页）
- Free-LLM Router 聚合多 key 于一个 OpenAI/Anthropic 兼容端点并自动故障切换
- 提供 JSON feed、Agent Skill 及 Claude Code/Codex/Cursor/OpenCode 配置指南

## 适用场景

- 找不需要信用卡的免费模型 API 来开发应用
- 给 Claude Code 等 agent 配置免费模型后端
- 把多个免费 key 聚合成一个端点，额度用完自动切换
- 跟踪免费额度的变动和下架情况

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L25: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1030 --> 1369
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341]
```

2026-11-19 1,058 → 2026-12-16 1,341（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `1a2b4f27a3ad` · [字段定义](../../DATASET.md)*
