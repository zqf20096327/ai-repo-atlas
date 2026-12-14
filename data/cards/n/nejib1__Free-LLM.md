# nejib1/Free-LLM

⭐ 1,325 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 供应商目录：每日核验额度与接入方式**

以清单+路由器双形态维护的免费 LLM API 聚合项目：82 个供应商、470+ 免费模型，表格每晚从数据库重建，逐家核对定价页与文档，标注是否需要信用卡/手机号/邮箱、速率与每日限额，并每日测试可用性。附带的 Free-LLM Router 在本地把多个免费 key 叠加到一个 OpenAI/Anthropic 兼容地址，配额用尽自动切换下一家；另提供 JSON 数据源、Agent Skill 及 15 个框架的接入示例。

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

- 82 个供应商、470+ 免费模型的免费额度目录，每晚重建并每日核验
- 标注各家注册门槛（无卡/邮箱/手机号/信用卡）与速率、每日限额
- Free-LLM Router：单一 OpenAI/Anthropic 兼容端点，故障自动切换免费 key
- 提供 JSON 数据源、Agent Skill 与 15 个框架的 starter 示例

## 适用场景

- 为编码代理（Claude Code、Codex、Cursor）寻找并配置免费模型来源
- 比较各家免费额度与注册门槛，选择合适的免费 API
- 用 Router 把多个小免费额度叠加成一个稳定端点使用

## 场景标签

`模型网关` `编码 Agent` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L108: - **Self-updating**: the provider list follows free-llm.com the same day, so dead offers drop out on their own

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1033 --> 1340
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315]
```

2026-11-19 1,058 → 2026-12-14 1,315（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `35812dcdb50b` · [字段定义](../../DATASET.md)*
