# nejib1/Free-LLM

⭐ 1,439 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**免费 LLM API 聚合目录+路由器：帮开发者找并整合免费模型**

每日校验的免费 LLM API 聚合仓库：收录 83 家免费 API 提供商、490+ 免费模型，标注注册门槛（是否需卡/手机/邮箱）、速率限制，表格每晚从数据库重建，附变更日志与 JSON 数据源。核心组件 Free-LLM Router 在本机暴露单一 OpenAI/Anthropic 兼容端点，将多个免费 key 叠加并在配额耗尽时故障转移，支持为 Claude Code、Codex、Cursor 等编码工具一键配置，另提供 15 个框架接入示例与 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83 家提供商、490+ 免费模型的每日校验目录，标注注册门槛与速率限制
- Free-LLM Router：本地单一 OpenAI/Anthropic 兼容端点，多 key 故障转移
- free-llm setup claude 一键为 Claude Code/Codex/OpenCode/aider 配置免费模型
- JSON 数据源、Agent Skill 及 15 个框架（LangChain、CrewAI、n8n 等）接入示例

## 适用场景

- 为个人项目找不用绑卡就能调用的免费 LLM API
- 给 Claude Code 等 coding agent 接上多个免费额度做故障转移
- 查询某款开源模型当前在哪些提供商处免费可用

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L103: free-llm                                # guided setup, then open http://localhost:4000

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4ff04679ba15` · [字段定义](../../DATASET.md)*
