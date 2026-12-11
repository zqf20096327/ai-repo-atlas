# nejib1/Free-LLM

⭐ 1,289 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**免费 LLM API 目录与路由器：收录 79 家免费服务并做故障转移**

每夜从 free-llm.com 数据库重建的免费 LLM API 清单：按永久免费层、无卡/需邮箱/需手机验证等口径整理 79 家服务商与 470+ 免费模型，标注速率限制、可用模型与近期免费额度变更日志；随附本地 Router，把多个免费 key 聚合为单一 OpenAI/Anthropic 兼容端点，一个服务商限流或不可用时切换下一个。提供 JSON 数据源、Agent Skill、15 个框架的入门示例与本地 Ollama 等 9 个自托管工具的收录。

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

- 每夜自动重建，逐家核对定价页并每日测试可用性
- Router 将多个免费 key 聚合为一个 OpenAI/Anthropic 兼容本地端点并做 failover
- 标注各服务的注册门槛（无卡/邮箱/手机/信用卡）与限流数据
- 提供 JSON 数据集、Agent Skill 与 Claude Code/Codex/Cursor/OpenCode 配置指南

## 适用场景

- 为个人项目找不需要信用卡的免费模型 API
- 让 Claude Code 等 coding agent 跑在免费额度上
- 本地运行 Ollama 等自托管推理工具做无限使用
- 跟踪免费层额度变动及时更换服务商

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L25: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1035 --> 1312
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1289]
```

2026-11-19 1,058 → 2026-12-11 1,289（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6224be0e03b8` · [字段定义](../../DATASET.md)*
