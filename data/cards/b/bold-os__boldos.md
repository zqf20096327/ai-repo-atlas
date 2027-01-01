# bold-os/boldos

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/bold-os/boldos) · [官网](https://boldos.co) · 个人维护

**为 AI agent 准备备用 Mac 并验证其改动是否生效**

安装在 macOS 之上的服务层，非操作系统：让 Mac mini 或闲置 MacBook 保持清醒、重启后自动恢复服务，供 AI agent 使用。通过 boldos keep 保活本地模型（Ollama）与用户命令；boldos verify 回读每项设置，失败自动回滚；内存耗尽时 lifeboat 停止大进程并记录。安装提供签名 .pkg 与源码构建（Rust），agent 可通过 Claude Code/Codex 按安装指引代为安装，风险变更需用户批准。要求 Apple silicon、macOS 26+、15 GB 磁盘，当前为 alpha 软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- boldos verify 回读设置并失败自动回滚
- boldos keep 保活 agent 或脚本持续运行
- 安装预设 server/shared/personal，改动前展示计划
- 提供 agent skill 与 loopback 仪表盘

## 适用场景

- 把备用 Mac 变成 AI agent 常驻工作机
- 让 coding agent 自主安装并配置 BoldOS
- 对 agent 的系统改动逐一回读验证

## 场景标签

 · 领域:AI agent 基础设施/系统运维

## 证据(README 行号)

> L8: BoldOS gets a spare Mac ready for agents: a Mac mini, or the old MacBook in your drawer. It is not an operating syst
> L17: - **It keeps your things running.** Local models with Ollama, and any command of yours, such as an agent
> L21: - **You decide the risky things.** An agent can run BoldOS, but it cannot approve its own risky change unless you l

## 星数曲线

```mermaid
xychart-beta
    title "bold-os/boldos 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a860751c9c4a` · [字段定义](../../DATASET.md)*
