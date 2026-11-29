# nejib1/Free-LLM

⭐ 1,165 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护

**免费 LLM API 目录与聚合路由器：聚合 79 家免费供应商于单一端点**

仓库由两部分组成：一是每晚从 free-llm.com 数据库重建的免费 LLM API 目录，覆盖 79 家供应商、460+ 免费模型，逐条记录速率限制、是否需要信用卡/手机号/邮箱，并跟踪免费层变动日志；二是 Free-LLM Router，将多个免费 key 聚合在一个 OpenAI 与 Anthropic 兼容的本地端点后，请求按可用性自动切换到下一个供应商。通过 npm 全局安装后运行 free-llm 命令，附带 Claude Code、Codex、Cursor、OpenCode 的配置指引。面向想零成本使用 LLM API 的开发者。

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

- 460+ 免费模型目录，标注限额、注册要求与免费层变动日志
- Router 将多个免费 key 聚合为单一 OpenAI/Anthropic 兼容端点，配额耗尽自动切换
- key 加密存储于本地、无账号、无遥测、零依赖
- 提供 Claude Code / Codex / Cursor / OpenCode 一键接入配置

## 适用场景

- 零预算下查找当前可用的免费 LLM API 及其限额
- 让编程 agent（Claude Code/Codex/Cursor）跑在免费模型上
- 多个小额免费计划聚合成一个大配额池自动故障切换
- 本地运行 Ollama 等自托管方案实现无限私用

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L24: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address
> L88: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L99: - **One address, every free key**: OpenAI, Anthropic Messages, Codex Responses, Ollama and MCP APIs

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1048 --> 1175
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165]
```

2026-11-19 1,058 → 2026-11-29 1,165（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3eea0ee33258` · [字段定义](../../DATASET.md)*
