# devxdh/tokrim

⭐ 57 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**为编码 agent 压缩终端输出、降低 LLM token 消耗的本地 CLI 代理**

用 Rust 编写的本地命令行代理（单二进制约 545 KB），置于 40 个常用命令（cargo、git、gh、kubectl、pytest 等）之前，在编码 agent 读取输出前剔除冗余内容，保留错误、行号、代码、diff 与合法 JSON。每份被截短输出在本地保存 .raw 备份（24 小时后删除）以便回查。通过 tkr init 为 Claude Code、Cursor、Codex CLI 等配置钩子自动接管命令。无代理服务器、无额外 AI 调用、无遥测。提供基准报告目录与复现脚本。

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

- 40 个常用命令的输出裁剪，错误与代码保持完整，合法 JSON 保持可解析
- tkr init --hook 为 Antigravity、Claude Code、Cursor、Codex、OpenCode 等安装自动重写钩子
- 每次截短保存本地 .raw 备份（0600 权限），agent 可读取完整原文
- tkr stats 统计本地节省的输出量与 token 估算

## 适用场景

- 让编码 agent 会话消耗更少 token、上下文更持久
- 保持测试与编译输出对 agent 可读的同时压缩体积
- 在 SSH、devcontainer、远程 agent 环境中统一接管命令输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A small local tool that trims long terminal output so your AI sessions last longer and cost less.
> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L70: tkr init --hook   # also installs auto-rewrite hooks/plugins (Antigravity, Claude, Cursor, Codex, OpenCode)

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 62
    line [7, 14, 18, 24, 37, 51, 57]
```

2026-12-16 7 → 2026-12-23 57（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d1d317b39c41` · [字段定义](../../DATASET.md)*
