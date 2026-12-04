# nejib1/Free-LLM

⭐ 1,222 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**为开发者聚合 75 家免费 LLM API 并提供带故障转移的本地路由**

从 free-llm.com 数据库每晚重建的免费 LLM API 清单：覆盖 75 家提供商、450+ 免费模型，标注是否需要信用卡/手机号/邮箱及速率限制，并每日验证可用性。附带 Free-LLM Router：本机 npm 安装后暴露一个 OpenAI/Anthropic 兼容端点，堆叠多个免费 key，配额耗尽时切换到下一家；密钥加密存储、无遥测。另提供 JSON 数据源、Agent Skill 与 Claude Code/Codex/Cursor/OpenCode 的接入指南。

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

- 75 家免费提供商清单，标注注册门槛（无卡/邮箱/手机号）与速率限制
- 每日对照各提供商定价页/文档验证，夜间重建表格
- Free-LLM Router：单一 OpenAI/Anthropic 兼容本地端点，多 key 故障转移
- JSON feed、Agent Skill 及 15 个框架的接入示例

## 适用场景

- 为个人项目找到无需信用卡的免费模型 API
- 把 Claude Code/Cursor 等编码代理接到免费模型上
- 多个免费额度通过路由器聚合避免限流
- 需要本地私有无限制使用时选本地工具方案

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L24: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L93: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L96: npm install -g github:nejib1/Free-LLM   # installs the `free-llm` command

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a08f668b6c4a` · [字段定义](../../DATASET.md)*
