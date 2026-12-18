# nejib1/Free-LLM

⭐ 1,356 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**为开发者聚合免费 LLM API 清单并提供本地路由端点**

该仓库每晚从 free-llm.com 数据库重建表格，收录 83 个提供免费额度的 LLM API 提供方与 480+ 免费模型，标注是否需要信用卡/手机号/邮箱及速率限制，并跟踪免费政策的每日变动。附带 Free-LLM Router：在本机暴露一个 OpenAI/Anthropic 兼容地址，将多个免费 key 堆叠，配额耗尽时自动切换下一提供方。提供 npm/脚本安装、15 个框架的接入模板、JSON 数据源与 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83 个免费 API 提供方、480+ 免费模型的目录，含注册门槛与速率限制
- 提供方每日测试验证，政策变动记入 changelog 与 STATUS
- Free-LLM Router 在本地合并多 key，暴露 OpenAI/Anthropic/Ollama/MCP 兼容端点
- 提供 15 个框架接入模板、10 个免费应用示例与 JSON 数据源

## 适用场景

- 为个人项目寻找无需信用卡的免费 LLM API
- 把 Claude Code、Codex、Cursor 等编码代理接到免费模型上
- 用路由器聚合多个免费 key 避免速率限制中断
- 查询某开源模型当前在哪些提供方免费可用

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L22: - 🔎 **Find**: which providers give free access, to which models, with what limits
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1029 --> 1385
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356]
```

2026-11-19 1,058 → 2026-12-18 1,356（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a0ff319b7088` · [字段定义](../../DATASET.md)*
