# nejib1/Free-LLM

⭐ 1,439 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录与本地路由器：聚合 82 家免费供应商**

维护免费 LLM API 供应商与模型的数据集：收录 82 家供应商、480+ 免费模型，每夜从 free-llm.com 数据库重建表格，标注各家限速、是否需要信用卡、每日可用性检查结果，并附 JSON 数据与 Agent Skill。附带 Free-LLM Router：本机运行的网关，将多家的免费 key 叠在同一个 OpenAI/Anthropic 兼容地址后，一家限流或失效时切换到下一家，面向 Claude Code、Codex、Cursor 等编码代理提供配置指引。供应商免费额度变动频繁，数据每日更新。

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

- 82 家供应商、480+ 免费模型的目录，每夜同步并每日测试可用性
- 每条记录标注限速、注册门槛（无需信用卡/邮箱/手机验证）
- Free-LLM Router 将多个免费 key 叠为一个 OpenAI/Anthropic 兼容端点并做故障切换
- 提供 15 个框架的接入示例与整套数据的 JSON 订阅

## 适用场景

- 找一家无需信用卡就能调用的免费 LLM API
- 给 Claude Code/Codex/Cursor 配免费模型后端
- 用一个本地地址聚合多个免费 key 避免单家限流
- 跟踪各家免费额度取消或恢复的变动

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L110: - **One address, every free key**: OpenAI, Anthropic Messages, Codex Responses, Ollama and MCP APIs

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1065 --> 1473
    line [1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439]
```

2026-11-25 1,099 → 2026-12-24 1,439（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `197c7d0c5d53` · [字段定义](../../DATASET.md)*
