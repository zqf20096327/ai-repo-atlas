# devxdh/tokrim

⭐ 73 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**Rust 本地 CLI 代理：裁剪终端输出以降低 coding agent 的 token 消耗**

以 `tkr` 命令运行的本地工具，置于 40 种常用 CLI 命令（git/cargo/pytest/gh/docker/kubectl 等）之前，在 agent 读取输出前剥离冗余内容，保留错误、行号、代码、diff 与可解析 JSON；每条被裁剪输出另存本地 `.raw` 备份（24 小时后删除），可通过 `tkr stats` 查看节省统计。通过 `tkr init --hook` 为 Claude Code、Cursor、Codex 等 agent 安装自动改写钩子，亦提供 stdio MCP 服务器供无钩子客户端使用。单二进制运行，无账号、无代理服务器、无遥测。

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

- 覆盖 40 种常用 CLI 命令的输出裁剪，支持 stdin 管道自动识别 JSON/HTML/diff/日志
- `tkr init --hook` 为 Claude Code、Cursor、Codex、Antigravity 等 agent 自动配置钩子
- 每次裁剪保留 `.raw` 本地备份（0600 权限，24 小时清理），供按需回读原文
- `tkr mcp` 提供零依赖 stdio JSON-RPC 服务器，暴露 3 个只读工具

## 适用场景

- coding agent 频繁跑测试与 git 命令时压缩输出、降低 token 费用
- 让 Claude Code/Cursor 等 agent 自动经由 tkr 清洗命令输出
- 无 shell 钩子的 MCP 客户端（如 Claude Desktop、Zed）接入紧凑化读取
- 统计并导出本地 token 节省卡片（PNG/SVG）

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L70: tkr init --hook   # also installs auto-rewrite hooks/plugins (Antigravity, Claude, Cursor, Codex, OpenCode, Pi)
> L104: `tkr mcp` is a zero-dependency stdio JSON-RPC 2.0 server exposing 3 read-only tools: `run_compact` (allowlist-only

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 79
    line [7, 14, 18, 24, 37, 51, 57, 73]
```

2026-12-16 7 → 2026-12-24 73（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `77cb81bc12d6` · [字段定义](../../DATASET.md)*
