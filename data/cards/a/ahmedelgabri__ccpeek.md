# ahmedelgabri/ccpeek

⭐ 41 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ahmedelgabri/ccpeek) · 个人维护

**本地索引并浏览 Claude Code 等编码 agent 的会话历史**

一个本地运行的 Web 应用，将 Claude Code、Pi、Codex CLI、OpenCode（Cursor 实验性支持）的会话索引为以会话为中心的数据库，涵盖对话、计划、todo、任务、shell 快照、文件历史、粘贴缓存、记忆与命令，并统计 token 用量与估算成本。提供面向 agent 的查询面（ccpeek query、/api/v1、ccpeek mcp）、文件变更驱动的实时更新与实验性终端视图。数据全部留在本机，唯一网络请求是每日下载 LiteLLM 公开价格表（可关闭）。另含基于 gitleaks 规则的密钥泄露扫描与导出、备份/恢复等归档维护命令。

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

- 索引多 agent 会话数据：对话、计划、todo、shell 快照、文件历史等，附 token 用量与成本估算
- 三种 agent 查询面：ccpeek query（JSON）、/api/v1（HTTP）、ccpeek mcp（MCP over stdio）
- 基于 gitleaks 150+ 规则的密钥泄露扫描（ccpeek scan）
- change feed 驱动的实时更新与实验性终端视图 ccpeek tui

## 适用场景

- 集中检索和浏览多个编码 agent 的历史会话与产出
- 按日/模型/工作区统计 agent 的 token 消耗与成本
- 扫描已索引历史中泄露的密钥与凭证
- 通过 MCP 让 agent 查询既有会话数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Explore your coding-agent history. A local web app that indexes
> L8: token usage and estimated cost, plus an agent-facing query surface
> L73: The server reads each agent's data from its default root (for Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "ahmedelgabri/ccpeek 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 32 --> 42
    line [33, 40, 41, 41]
```

2026-11-20 33 → 2026-12-19 41（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7d9dba1ad50f` · [字段定义](../../DATASET.md)*
