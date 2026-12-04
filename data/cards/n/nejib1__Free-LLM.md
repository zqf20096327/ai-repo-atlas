# nejib1/Free-LLM

⭐ 1,222 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录与本地路由：聚合 75 家免费渠道给开发者**

以每日更新的免费 LLM API 目录为主体：按注册门槛（无卡/邮箱/手机号）与速率限制整理 75 家服务商、450+ 免费模型，记录免费档位变动历史，并以 JSON 数据源、Agent Skill 与 15 个框架接入模板发布。附带 Free-LLM Router：npm 全局安装后在本机提供 OpenAI/Anthropic 兼容单一端点，聚合多个免费 key 并在配额耗尽时故障转移，支持为 Claude Code/Codex/Cursor 等生成配置。数据每晚从 free-llm.com 数据库重建，各服务商每日验证。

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

- 75 家服务商、450+ 免费模型的目录，标注注册要求与速率限制，每日验证
- 免费档位变动日志（新增/失效记录）与 STATUS 每日测试页
- Free-LLM Router：单一 OpenAI/Anthropic 兼容本地端点，多 key 故障转移，key 加密存储无遥测
- JSON 数据源 + Claude Agent Skill + 15 个框架启动模板

## 适用场景

- 为个人项目寻找无需信用卡的免费模型 API 并比较限额
- 把 Claude Code/Cursor 等编码代理切换到免费模型上运行
- 在免费配额之间自动故障转移，避免 429 限流中断
- 以 JSON 订阅方式在自己的工具中消费免费模型数据

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L19: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L24: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L91: ## ⚡ Free-LLM Router: many small free plans, one big one

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1042 --> 1238
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222]
```

2026-11-19 1,058 → 2026-12-04 1,222（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `90cbd5d9b6f7` · [字段定义](../../DATASET.md)*
