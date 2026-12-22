# nejib1/Free-LLM

⭐ 1,415 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录与本地路由器：帮开发者找免费模型并统一接入**

收录 84 家免费 API 提供商与 490+ 免费模型的目录，每晚从数据库重建，标注各家的免费额度、是否需要绑卡/手机号/邮箱，并每日验证可用性。附带 Free-LLM Router：本机运行，将多个免费 key 聚合为单一 OpenAI/Anthropic 兼容端点，提供商满额时自动故障转移，key 加密存储、无遥测。提供 JSON 数据源、Agent Skill、15 个框架的接入示例与 10 个免费 AI 应用示例文件。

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

- 84 家提供商、490+ 免费模型目录，标注免费额度与注册门槛（绑卡/手机号/邮箱）
- 每晚从 free-llm.com 数据库重建表格，提供商每日 tested，变更记录进 changelog
- Free-LLM Router 聚合多个免费 key 为单一 OpenAI/Anthropic 兼容地址并自动 failover
- 提供 JSON feed、Agent Skill、Claude Code/Codex/Cursor/OpenCode 配置指南

## 适用场景

- 找不需要绑卡、免费额度明确的 LLM API
- 把多个小额免费额度聚合给 Claude Code 等编码 agent 用
- 免费额度撞到 429 限流时自动切换到其他提供商
- 为 LangChain/n8n 等框架接入免费模型做起步配置

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L22: - 🔎 **Find**: which providers give free access, to which models, with what limits
> L25: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L107: - **One address, every free key**: OpenAI, Anthropic Messages, Codex Responses, Ollama and MCP APIs

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1055 --> 1447
    line [1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415]
```

2026-11-23 1,087 → 2026-12-22 1,415（+328）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `94f4caa4943a` · [字段定义](../../DATASET.md)*
