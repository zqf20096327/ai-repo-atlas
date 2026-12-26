# devxdh/tokrim

⭐ 106 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**为 AI 编码代理修剪终端输出，省 token 降成本**

本地运行的 Rust CLI（tkr），放在 49 个常用命令（cargo、git、gh、curl 等）前，剔除机器人评论、重复编译错误、网页噪声，仅保留错误、行号、代码、diff 和合法 JSON，供 Claude Code、Cursor、Codex 等编码代理读取。每条被裁剪的输出以 0600 权限保存为 .raw 备份、24 小时后删除，代理可回读原文。tkr init 可为 10+ 个代理自动配置 hooks 或插件，另有 tkr mcp 提供 4 个只读工具给无 hook 的 MCP 客户端，tkr stats/audit 统计实际节省。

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

- tkr init --hook 为 10+ 个编码代理自动配置 hooks/插件/MCP
- 每条裁剪输出保存 .raw 本地备份（24 小时保留），保证可完整回读
- tkr audit 在改配置前预测估节省，tkr stats 导出 PNG/SVG 统计卡
- 本地运行：无账号、无代理服务器、无额外 AI 调用、无遥测

## 适用场景

- 让编码代理会话消耗更少 token、降低 API 费用
- 压缩 cargo test / git log 等输出，保持代理上下文干净
- 在接入前用 tkr audit 评估自己仓库能节省多少

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19:  tkr init --hook sets up AI agents, Claude Code runs cargo test, git log, and gh api through tkr automatically, and
> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L111: `tkr mcp` is a small built-in local server with 4 read-only tools: `run_compact` (allowlisted commands only, no sh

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1e7430cddc03` · [字段定义](../../DATASET.md)*
