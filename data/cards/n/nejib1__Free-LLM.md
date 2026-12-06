# nejib1/Free-LLM

⭐ 1,244 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**面向开发者的免费 LLM API 目录（77 家/450+ 模型）+ 本地路由器**

该仓库每日核查并汇总 77 家免费 LLM API 供应商与 450+ 免费模型，标注每家的注册门槛（无卡/邮箱/手机）、速率限制与可用模型，数据每夜从 free-llm.com 数据库重建，并记录免费额度变动日志。附带 Free-LLM Router：在本机提供单个 OpenAI/Anthropic 兼容端点，聚合多个免费 key 并做故障转移；提供 npm/脚本安装方式、15 个框架的接入示例、JSON 数据源与 Agent Skill。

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

- 77 家供应商的免费额度、注册门槛与模型清单，每夜自动重建
- Free-LLM Router 将多个免费 key 聚合为单端点并做配额故障转移
- 提供 Claude Code/Codex/Cursor/OpenCode 的免费模型接入指南
- 整库数据以 JSON feed 与 Agent Skill 形式分发

## 适用场景

- 为编码代理（Claude Code/Cursor 等）寻找并配置免费模型后端
- 比较各供应商免费额度与注册要求后选择接入方案
- 用路由器把多个小额免费额度聚合成一个可用端点
- 在应用中接入 OpenAI 兼容的免费模型请求示例

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L22: - 🔎 **Find**: which providers give free access, to which models, with what limits
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1040 --> 1262
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244]
```

2026-11-19 1,058 → 2026-12-06 1,244（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `17514ac839d6` · [字段定义](../../DATASET.md)*
