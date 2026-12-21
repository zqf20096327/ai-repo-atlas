# devxdh/tokrim

⭐ 37 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**为 AI 编码代理清理 CLI 与网页输出的 Rust 代理，削减 token 浪费**

单二进制 Rust CLI 代理，位于 gh/glab/kubectl/docker/git/pytest/curl/wget 之前，用固定格式规则在本地清理输出：剥离 HTML 噪音、ANSI 颜色、时间戳、null JSON 字段，保留代码块、错误栈、合法 JSON 与退出码，并将原始输出另存为 .raw 备份文件供回查。通过 tkr init 自动写入 Antigravity/Gemini CLI、Claude Code、Codex CLI、Cursor、Windsurf 等代理的配置规则，支持 PreToolUse hook 改写命令；tkr stats 统计累计节省。含已知限制：无法处理纯客户端渲染的 SPA 与 bot CAPTCHAs。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust 代理，本地清理 8 类 CLI/网页输出（Markdown/日志/JSON/HTML/Diff/Git/pytest/列表）
- tkr init 自动配置 6 个全局 AI 代理及 Groq CLI/Aider/Cline 项目级规则
- 原始输出以 0600 权限保存为 .raw 备份，24 小时自动删除
- 允许清单路由：未知命令、重定向与二进制文件原样透传，保留退出码

## 适用场景

- 让 Claude Code 等编码代理读取 gh/kubectl/docker 输出时减少 token 消耗
- 代理抓取网页文档时剥离导航与脚本标签
- 用 tkr stats 跟踪团队代理调用的 token 节省量

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L15: `tkr` is a small, single-binary Rust proxy that sits in front of `gh`, `glab`, `kubectl`, `docker`, `git`, `pytest`
> L56: ### 1. Wire it into your AI agent

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 40
    line [7, 14, 18, 24, 37]
```

2026-12-16 7 → 2026-12-21 37（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e64de0f1620d` · [字段定义](../../DATASET.md)*
