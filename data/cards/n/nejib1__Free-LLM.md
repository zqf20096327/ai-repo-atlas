# nejib1/Free-LLM

⭐ 1,289 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**为开发者聚合免费 LLM API 并提供统一路由入口**

每日重建的免费 LLM API 清单：收录 79 家提供方的 460+ 免费模型，标注每家的限速、是否需绑卡/手机/邮箱，并按永久免费档等类别组织；数据夜间从 free-llm.com 数据库同步并每日测试可用性。附带 Free-LLM Router：本地运行的路由器，把多个免费 key 叠在同一个 OpenAI/Anthropic 兼容地址后，配额用尽自动切换；提供安装脚本、npm 安装方式、JSON 数据源与 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 79 家提供方、460+ 免费模型的每日验证清单与变更日志
- Free-LLM Router 提供单一 OpenAI/Anthropic 兼容端点并做故障切换
- 同一开源模型在多家提供方的免费可得性对照表
- JSON 数据源、15 个框架 starter 与 Agent Skill

## 适用场景

- 为 Claude Code、Codex、Cursor 等编码代理配置免费模型
- 按限速与注册要求挑选合适的免费 API 提供方
- 用路由器把多个小额免费额度叠成一个可用端点
- 本地运行模型做无限量私有使用

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L26: - 🤖 **Plug it into your stack**: starters for 15 frameworks (LangChain, CrewAI, Vercel AI SDK, n8n…), an Agent Skil

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1035 --> 1312
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289]
```

2026-11-19 1,058 → 2026-12-10 1,289（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5da06b0c943e` · [字段定义](../../DATASET.md)*
