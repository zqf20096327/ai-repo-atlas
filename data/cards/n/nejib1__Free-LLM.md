# nejib1/Free-LLM

⭐ 1,230 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录与本地 Router：集中查找并聚合免费模型接口**

该仓库追踪 77 个提供免费额度的 LLM API 服务商与 460+ 免费模型，数据每晚从 free-llm.com 数据库重建，每日验证可用性并记录免费额度的变更历史。条目标注是否需要信用卡/手机号/邮箱及速率限制；另提供 Free-LLM Router，在本地暴露一个 OpenAI/Anthropic 兼容地址，聚合多个免费 key 并在配额耗尽或服务不可用时切换到下一个可用服务商。面向寻找免费模型接入方式的开发者与编程 agent 用户。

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

- 77 个免费 API 服务商、460+ 免费模型的目录，每晚重建并每日验证
- 每个条目标注注册门槛（无卡/邮箱/手机号）与速率限制
- Free-LLM Router 将多个免费 key 聚合为单一 OpenAI/Anthropic 兼容端点并做故障切换
- 提供 Claude Code/Codex/Cursor/OpenCode 接入指南与 JSON 数据源、Agent Skill

## 适用场景

- 为编程 agent（Claude Code/Cursor）找免费可用的模型端点
- 比较各服务商免费额度与注册门槛后选择接入方
- 用 Router 把多个小额免费额度聚合成一个稳定地址

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1041 --> 1247
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230]
```

2026-11-19 1,058 → 2026-12-05 1,230（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `546d44e9b9c9` · [字段定义](../../DATASET.md)*
