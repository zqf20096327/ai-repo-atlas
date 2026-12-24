# devxdh/tokrim

⭐ 73 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**给编码 agent 精简 CLI 输出的本地 Rust 工具，降低 token 消耗**

tkr 是一个 Rust 编写的本地命令行工具，置于 40 个常用 CLI（git、cargo、pytest、kubectl、curl 等）之前，在 agent 读取输出前剔除冗余内容，保留错误、行号、代码、diff 与合法 JSON；被裁剪的原文以 .raw 文件本地备份 24 小时可回读。通过 tkr init 为 Claude Code、Cursor、Codex、Antigravity、OpenCode、Windsurf 等安装 hook 自动改写，提供 tkr stats 统计本机节省量。单二进制、无账号、无代理服务器、无遥测，MIT 许可。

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

- tkr init --hook 为 Antigravity/Claude/Cursor/Codex/OpenCode 等自动安装改写 hook
- 覆盖 40 个常用工具，保留错误与代码，JSON 压缩后保持可解析
- 被裁剪输出本地备份（0600 权限，24 小时保留）可完整回读
- tkr stats 按工具统计本机裁剪量与 token/费用估算

## 适用场景

- 让编码 agent 在运行 cargo test / git log 时少消耗 token
- 长会话中避免重复编译错误与原始网页挤占上下文
- SSH 远程或 devcontainer 环境中接入远程 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L70: tkr init --hook   # also installs auto-rewrite hooks/plugins (Antigravity, Claude, Cursor, Codex, OpenCode)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cf6736e5d6de` · [字段定义](../../DATASET.md)*
