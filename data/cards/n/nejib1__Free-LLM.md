# nejib1/Free-LLM

⭐ 1,510 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**为开发者聚合 92 家免费 LLM API 与 570+ 模型的目录及路由器**

目录与路由器二合一：仓库基于 free-llm.com 数据库每晚重建免费 LLM API 清单，覆盖 92 家 provider 与 570+ 免费模型，标注各家是否需要信用卡/电话/邮箱、速率限制与免费层变动，并每日检测可用性。Free-LLM Router 在本机提供一个 OpenAI/Anthropic 兼容端点，把多个免费 key 堆叠并在配额用尽或故障时切换到下一个 provider。另提供 15 个框架启动模板、Agent Skill、JSON 数据集与 Claude Code/Codex/Cursor 接入指南，面向想零成本接入 LLM 的开发者。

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

- 92 家 provider、570+ 免费模型的清单，每日验证可用性
- 每条标注卡片/电话/邮箱要求与速率限制
- Free-LLM Router：单一 OpenAI/Anthropic 兼容地址，故障转移
- JSON feed、Agent Skill 与 15 个框架启动模板

## 适用场景

- 为 Claude Code 或 Cursor 配置免费模型端点
- 比较各免费 LLM API 的限制与注册门槛
- 用路由器合并多个免费配额并自动切换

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1161 --> 1541
    line [1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439, 1449, 1456, 1462, 1474, 1499, 1510]
```

2026-12-02 1,192 → 2026-12-31 1,510（+318）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `142c7da0fab5` · [字段定义](../../DATASET.md)*
