# stet-dev/stet

⭐ 4 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/stet-dev/stet) · [官网](https://getstet.dev) · 组织维护

**给 AI 编码代理设护栏的 CLI+MCP 服务器，防止破坏既有功能**

面向使用 AI 编码工具的团队的 CLI 与 MCP 服务器：通过任务范围声明（scope）、行为锁（lock）、快照锁（snapshot）三类机制，拦截超出任务范围或破坏已锁定行为的代码改动；提供 charter 同步 AGENTS.md/CLAUDE.md、上下文包生成、决策日志、Linear 工单集成、PR 描述生成与 lint、GitHub Action 报告等功能。零依赖，Node 18+，无账号，代码不离开本机，网络调用仅限版本检查与可选 Linear 工单拉取。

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

- scope guard 标记超出任务范围的文件改动（含已提交的）
- 快照锁以命令输出为基线捕获无人写测试的回归，--mask 处理易变输出
- stet report 无 AI 检测 diff 中的 AI 红旗：删测试、删断言、@ts-ignore 等
- stet mcp 将全部功能以 MCP 工具暴露给 Claude Code/Cursor 等客户端

## 适用场景

- 防止 AI 代理顺手改动任务外的文件或悄悄修改失败的测试
- 锁定导出格式、API 路由等无测试覆盖的行为不被回归
- 用 stet pr 从真实 diff 和工单生成符合格式要求的 PR 描述

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Stet is a free, open-source CLI and MCP server for teams using **Claude Code, Cursor, Codex, GitHub Copilot, Windsur
> L25: - **MCP server.** `stet mcp` exposes all of this as tools to Claude Code, Cursor and any MCP client.
> L122: |`stet report [--base main] [--auto] [--out report.md] [--strict] [--annotate] [--summary-json f.json]`|The pull r

## 星数曲线

```mermaid
xychart-beta
    title "stet-dev/stet 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b9356803243e` · [字段定义](../../DATASET.md)*
