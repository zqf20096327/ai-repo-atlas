# baalimago/clai

⭐ 154 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/baalimago/clai) · 个人维护

**给终端高级用户的命令行 AI agent 工具，提供上下文工程控制**

clai 是一个 unix 风格的命令行 agentic harness（batteries not included），面向希望在终端或以 SDK 形式完全掌控 agentic 用法的用户。功能包括 shell 上下文注入系统提示模板、会话导入、Agent Skills、Profile 预设、按动词（strong/fast/cheap）的模型回退、-loop 自验证循环、结构化 JSON 输出、MCP 客户端支持、双向图片处理与 git 风格的配置同步。通过 curl 脚本或 go install 安装，man 手册记录全部命令。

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

- shell 上下文注入与可配置系统提示模板
- -loop 迭代至 -check 通过的自验证查询循环
- 动词化模型回退（strong/fast/cheap）与多供应商接入
- MCP 客户端支持与 Agent Skills 导入

## 适用场景

- 在终端管道中组合使用 LLM 处理数据流
- 以 SDK 或 CLI 形式构建自定义 agentic 工作流
- 跨机器同步配置与对话记录
- 通过 -response-format 获取结构化 JSON 输出

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  <code>clai</code> ( /klaɪ/ , like "cli" in " cli mate") is a unix-like command line agentic harness, batteries not 
> L46: - **Model fallback** - Name a verb (`strong`, `fast`, `cheap`) instead of a model: each machine resolves it to its 

## 星数曲线

```mermaid
xychart-beta
    title "baalimago/clai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 152 --> 155
    line [153, 154, 154]
```

2026-12-03 153 → 2027-01-01 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ca7e3c8dd368` · [字段定义](../../DATASET.md)*
