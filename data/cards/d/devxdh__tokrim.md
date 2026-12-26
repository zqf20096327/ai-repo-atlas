# devxdh/tokrim

⭐ 106 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**为编码 agent 精简 CLI 输出的本地 token 削减工具**

用 Rust 编写的本地 CLI 工具（tkr），位于约 40 个常用命令（git、cargo、pytest、curl、gh、docker 等）之前，在编码 agent 读取输出前剔除噪音，保留错误、行号、代码、diff 与合法 JSON；每份被删减的输出在本地保存 .raw 备份（24 小时后删除），可回读原始内容。tkr init 自动检测已装的 agent 并写入规则或 hook，tkr mcp 为无 hook 的 GUI 客户端提供 3 个只读 MCP 工具，tkr audit/stats 用于预估与统计节省量。无账号、无代理服务器、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前置拦截约 40 个常用 CLI 命令的输出并按三条规则精简
- 每次删减均保存本地 .raw 备份，24 小时后删除，支持原始内容回读
- tkr init 自动检测 agent，支持 11+ 个 agent 的 hook/插件/MCP 配置
- tkr audit 与 tkr stats 提供本地实测与节省量统计

## 适用场景

- 让编码 agent 在同一场会话里读取更少命令输出、延长可用上下文
- 接入 Claude Code/Cursor/Codex 等 agent 后自动精简工具输出
- 在改造 agent 配置前用 tkr audit 评估仓库的输出冗余情况

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L71: tkr init --hook   # also installs auto-rewrite hooks/plugins (Antigravity, Claude, Cursor, Codex, OpenCode, Pi)
> L109: `tkr mcp` is a small built-in local server with 3 read-only tools: `run_compact` (allowlisted commands only, no sh

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 115
    line [7, 14, 18, 24, 37, 51, 57, 73, 91, 106]
```

2026-12-16 7 → 2026-12-26 106（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `64cc73cdde71` · [字段定义](../../DATASET.md)*
