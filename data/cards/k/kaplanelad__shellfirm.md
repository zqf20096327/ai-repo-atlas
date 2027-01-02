# kaplanelad/shellfirm

⭐ 958 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kaplanelad/shellfirm) · [官网](https://shellfirm.vercel.app/) · 个人维护

**为终端命令与 AI coding agent 提供危险命令拦截的安全防护层**

shellfirm 在 shell 命令执行前进行检查，内置 23 组共 532 条规则，覆盖 git、Kubernetes、Docker、云平台、数据库、凭据外泄等场景；高危命令通过数学题/确认挑战拦截，deny 列表直接阻断。支持 8 种 shell 的 hook 集成，可按上下文（SSH、root、受保护分支、生产集群）提升挑战强度，并提供团队策略、审计日志与 agent 会话回放。AI 部分包括为 Claude Code、Cursor、Codex CLI 等九个 agent 安装阻断 hook 与 MCP server，另有实验性 LLM 命令审查。通过 npm、Homebrew、Cargo 或预编译二进制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 532 条内置检查规则，覆盖 23 组命令风险场景
- 支持 8 种 shell hook 与 9 个 AI agent 的阻断集成
- 上下文感知升级：SSH/root/生产环境自动加强挑战
- 审计日志（JSONL）与 agent 会话只读回放分析

## 适用场景

- 防止 AI agent 执行 rm -rf、force push 等破坏性命令
- 拦截人工误操作的危险 shell 命令
- 团队仓库内统一强制命令安全策略
- 回放检查过往 agent 会话中被拦截的风险命令

## 场景标签

 · 领域:开发者工具/终端安全

## 证据(README 行号)

> L37: - **MCP server and agent hooks** — blocking hooks for Claude Code, Cursor, Codex CLI, Gemini CLI, Qwen Code, Copilo
> L88: `shellfirm connect <agent>` installs a hook that runs before the agent's
> L26: - **532 built-in checks across 23 groups** (filesystem, git, Kubernetes, Terraform, Docker, AWS, GCP, Azure, Heroku

## 星数曲线

```mermaid
xychart-beta
    title "kaplanelad/shellfirm 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-21", "2027-01-02"]
    y-axis "stars" 954 --> 958
    line [955, 956, 955, 956, 957, 957]
```

2026-12-04 955 → 2027-01-02 957（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d135b2e50467` · [字段定义](../../DATASET.md)*
