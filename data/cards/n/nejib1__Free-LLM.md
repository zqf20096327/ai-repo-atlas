# nejib1/Free-LLM

⭐ 1,176 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**免费 LLM API 目录与路由器：聚合 75 家免费额度入口**

每晚从 free-llm.com 数据库重建的免费 LLM API 聚合清单，覆盖 75 家提供商、450+ 免费模型，标注各家是否需信用卡/手机号/邮箱、速率与每日限额，并提供每日可用性检测（STATUS.md）。附带的 Free-LLM Router 通过 npm 全局安装后在本地运行，把多个免费 key 叠在同一个 OpenAI/Anthropic 兼容端点后，带故障转移；密钥本地加密存储，零依赖、无遥测。另提供 JSON 数据源与 Agent Skill。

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

- 75 家免费提供商、450+ 免费模型的清单，每晚自动重建并每日验证可用性
- Free-LLM Router：单一 OpenAI/Anthropic 兼容端点聚合多个免费 key，含故障转移
- 标注各提供商的注册门槛（无卡/邮箱/手机号）与速率限额
- 提供 15 个框架接入起始模板、JSON 数据源与 Agent Skill

## 适用场景

- 为 Claude Code、Codex、Cursor 等编码代理配置免费模型接入
- 某家免费额度用尽时通过路由器自动切换到其他可用提供商
- 查找某个开源模型当前在哪些平台有免费入口

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L19: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L24: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L91: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1047 --> 1187
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1176]
```

2026-11-19 1,058 → 2026-12-01 1,176（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `33b71e381232` · [字段定义](../../DATASET.md)*
