# devxdh/tokrim

⭐ 24 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**为 AI coding agent 裁剪 gh/curl 输出、节省 token 的 CLI 工具**

tkr 是一个 Rust 编写的命令行包装器，置于 gh、curl、wget 之前，用固定格式规则在本地清理输出：剥离 base64 图片、badge 表格、ANSI 颜色、时间戳、null JSON 字段、HTML 导航/脚本等噪音，保留代码块、错误行、review 评论与退出码。提供 tkr init 自动向已装的 AI coding agent 写入使用规则，支持 Gemini CLI、Claude Code、Codex CLI、Cursor 等；修剪超过阈值时备份原始输出到 .raw 文件（24 小时后删除）。本地运行，不调用模型 API。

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

- 对 gh/curl/wget 输出做本地格式清洗（Markdown/CI 日志/JSON/HTML 四类规则）
- tkr init 自动配置多种 AI coding agent 的全局规则文件
- 超阈值修剪时保存原始输出到 0600 权限 .raw 文件，24 小时自动清理
- 保留 exit code、stderr 透传，保证 gh api 输出仍是合法 JSON

## 适用场景

- 让 AI coding agent 读取 GitHub PR/issue/CI 日志时减少 token 消耗
- 用 curl 抓网页文档给 agent 上下文前先去噪
- 需要回看被修剪内容时通过 .raw 文件本地检索原始输出

## 场景标签

 · 领域:开发者工具/LLM 上下文优化

## 证据(README 行号)

> L8: **`tkr` strips noise from `gh`, `curl`, and `wget` output before your AI agent reads it.**
> L12: `tkr` is a small Rust binary that sits in front of `gh`, `curl`, and `wget`. It cleans output locally using fixed f
> L67: Run `tkr init` to automatically add `tkr` rules to any installed AI coding agent on your machine (or pass `--all` /

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6 --> 25
    line [7, 14, 18, 24]
```

2026-12-16 7 → 2026-12-20 24（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5726e69cf985` · [字段定义](../../DATASET.md)*
