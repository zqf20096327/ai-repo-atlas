# nejib1/Free-LLM

⭐ 1,356 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**汇总83家免费LLM API与480+免费模型并提供本地路由的开发者资源**

该仓库包含两部分：一是每日从 free-llm.com 数据库重建的免费 LLM API 清单，按永久免费层、免费试用等类别组织 83 家提供商与 480+ 免费模型，标注各家的注册门槛（是否需要信用卡/手机号/邮箱）与速率限制；二是 Free-LLM Router，一个本地运行的路由程序，把多个免费 key 挂在同一个 OpenAI/Anthropic 兼容端点后面，单提供商限流时自动切换。面向需要零成本接入 LLM API 的开发者，附 Claude Code/Codex/Cursor 配置指南、15 个框架示例与 JSON 数据源。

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

- 83 家免费 API 提供商清单，每日校验并标注注册门槛与速率限制
- Free-LLM Router 提供单一 OpenAI/Anthropic 兼容本地端点，多 key 故障切换
- 附 Claude Code、Codex、Cursor、OpenCode 四类编码工具的接入指南
- 提供 15 个框架（LangChain、CrewAI、Vercel AI SDK 等）的示例与 JSON 数据源

## 适用场景

- 为个人项目寻找无需信用卡的免费 LLM API 并比较限额
- 用本地路由聚合多个免费 key 给编码 Agent 供流量分摊
- 某家免费层失效时快速切换到提供相同模型的其他提供商

## 场景标签

`精选清单` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L107: - **One address, every free key**: OpenAI, Anthropic Messages, Codex Responses, Ollama and MCP APIs

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1029 --> 1385
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356]
```

2026-11-19 1,058 → 2026-12-18 1,356（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3dd5ac198f2b` · [字段定义](../../DATASET.md)*
