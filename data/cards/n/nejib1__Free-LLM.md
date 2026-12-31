# nejib1/Free-LLM

⭐ 1,510 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录+本地路由器：聚合92家免费渠道**

以目录与路由器两部分组成的资源项目：目录部分每晚从 free-llm.com 数据库重建，收录 92 家提供免费额度的 API 提供商与 570+ 免费模型，标注限流、是否需信用卡/手机号/邮箱，并每日自动检测可用性；路由器部分在本机暴露一个 OpenAI/Anthropic 兼容端点，将多个免费 key 聚合并做故障切换，可为 Claude Code、Codex、Cursor 等编码工具一键配置。另提供 JSON 数据集、Agent Skill 与 15 个框架的接入示例。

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

- 92 家免费 API 提供商与 570+ 免费模型的每日验证目录
- Free-LLM Router：单一 OpenAI/Anthropic 兼容端点聚合多 key 并 failover
- free-llm setup 命令一键配置 Claude Code/Codex/OpenCode/aider
- JSON feed 与面向 agent 的 Agent Skill 数据分发

## 适用场景

- 为零预算项目寻找无需信用卡的免费模型 API
- 把多个小额免费额度聚合成一个稳定端点供编码 agent 使用
- 跟踪各提供商免费额度的开通与下线动态

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2e91854e4d20` · [字段定义](../../DATASET.md)*
