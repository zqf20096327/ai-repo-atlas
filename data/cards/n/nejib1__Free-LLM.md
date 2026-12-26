# nejib1/Free-LLM

⭐ 1,462 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**为开发者聚合每日验证的免费 LLM API 与路由工具**

追踪 88 个提供免费额度的 LLM API 服务商与 500+ 免费模型，每晚从数据库重建表格，逐条标注是否需要信用卡/手机号/邮箱及速率限制，并每日测试各服务商可用性。附带 Free-LLM Router：在本地把多个免费 key 叠加到一个 OpenAI/Anthropic 兼容地址，配额耗尽自动切换；提供 15 个框架的接入示例、Agent Skill 与 JSON 数据源。支持 npm、PowerShell、shell 脚本安装，密钥本地加密存储。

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

- 88 个免费 API 服务商、500+ 模型，每晚重建并每日可用性检测
- Free-LLM Router 将多个免费 key 叠加为单一 OpenAI/Anthropic 兼容端点并自动故障转移
- 标注各服务商的注册门槛（无卡/邮箱/手机号）与速率限制
- 提供 JSON feed、Agent Skill 与 15 个框架的接入示例

## 适用场景

- 为零成本接入免费 LLM API 挑选服务商
- 把 Claude Code、Codex、Cursor 等编码代理接到免费模型上
- 用路由器合并多个免费额度避免触发限流

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L21:  free-llm.com: every free LLM API with limits, card status and a daily live check
> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1112 --> 1487
    line [1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439, 1449, 1456]
```

2026-11-27 1,143 → 2026-12-26 1,456（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a067c4666f85` · [字段定义](../../DATASET.md)*
