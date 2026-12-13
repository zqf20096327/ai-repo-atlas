# nejib1/Free-LLM

⭐ 1,309 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**为开发者聚合 82 家免费 LLM API 提供商与 470+ 免费模型的目录**

每晚从 free-llm.com 数据库重建的免费 LLM API 清单：按永久免费档、付费试用、限时限额三类区分提供商，逐条标注是否需要信用卡/手机号/邮箱及速率限额，并每日验证可用性。附带 Free-LLM Router：本地运行的 OpenAI/Anthropic 兼容端点，将多个免费 key 聚合到单一地址并提供故障转移；另提供 15 个框架的接入示例、Agent Skill、JSON 数据集与 CLI 安装脚本。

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

- 82 家提供商、470+ 免费模型的目录，标注各家的注册门槛与速率限额
- 提供商每日测试验证，免费档变动有 changelog 与 RSS
- Free-LLM Router 在本地提供 OpenAI/Anthropic 兼容单端点与故障转移
- 提供 JSON 数据集、Agent Skill 与 15 个框架的接入示例

## 适用场景

- 为编码代理（Claude Code/Codex/Cursor）找免费模型接入方式
- 在多个免费提供商之间切换避免撞限额
- 本地聚合多个免费 key 为一个统一端点

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L92: ## ⚡ Free-LLM Router: many small free plans, one big one
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 1033 --> 1334
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309]
```

2026-11-19 1,058 → 2026-12-13 1,309（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `899df22d4b8c` · [字段定义](../../DATASET.md)*
