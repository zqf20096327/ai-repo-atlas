# kaplanelad/shellfirm

⭐ 956 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/kaplanelad/shellfirm) · [官网](https://shellfirm.vercel.app/) · 个人维护

**为终端命令与 AI agent 拦截危险 shell 命令的安全护栏**

以 shell hook 与 agent hook 两种方式在命令执行前做风险拦截：内置 532 项检查覆盖文件系统、git、Kubernetes、云平台等 23 组，按严重程度分级，高危上下文（SSH、root、保护分支、生产集群）升级验证难度，deny 名单直接阻断；同时提供团队策略、JSONL 审计日志、影响面评估与更安全替代命令建议。对 AI 编码 agent 提供一键接入的 hook 与 MCP 工具，支持对历史会话做只读回放审计。通过 npm、Homebrew、Cargo 或二进制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 532 项内置检查覆盖 23 组工具（git/K8s/云平台/数据库等），全部默认开启
- 上下文感知升级：SSH、root、保护分支、生产集群时验证更严格
- 为 9 个 AI 编码 agent 提供 hook 接入，4 个 agent 配套 MCP 服务器
- 审计日志（JSONL、密钥脱敏）与 Claude Code/Codex CLI 会话只读回放

## 适用场景

- 防止 AI agent 执行 rm -rf、force push 等破坏性命令
- 团队仓库统一提交 .shellfirm.yaml 强制安全策略
- 接入 hook 前先回放历史 agent 会话，预览会拦截哪些命令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: - **532 built-in checks across 23 groups** (filesystem, git, Kubernetes, Terraform, Docker, AWS, GCP, Azure, Heroku
> L37: - **MCP server and agent hooks** — blocking hooks for Claude Code, Cursor, Codex CLI, Gemini CLI, Qwen Code, Copilo
> L187: The shell hooks check what you type at the interactive prompt. AI agents

## 星数曲线

```mermaid
xychart-beta
    title "kaplanelad/shellfirm 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 948 --> 958
    line [949, 954, 956, 957, 956, 955, 954, 953, 954, 955, 954, 955, 954, 955, 956, 955, 956]
```

2026-11-07 949 → 2026-12-07 956（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0de0dc58cd81` · [字段定义](../../DATASET.md)*
