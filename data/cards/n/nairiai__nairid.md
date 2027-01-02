# nairiai/nairid

⭐ 26 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nairiai/nairid) · [官网](https://nairi.ai) · 组织维护

**开发者用：把本机编码 agent 接入 Nairi 平台的守护进程**

nairid 是 Nairi 平台的 agent 守护进程：在用户自己的机器上运行编码 agent CLI（Claude Code/Codex/OpenCode），并连接到 Nairi，使团队可从 Slack、Discord 等渠道派发任务。机制包括：从 GitHub 克隆仓库、自动创建分支/提交/开 PR、git worktree 支持并发任务、两种权限模式（默认 secure，agent 不能自行 push；bypass 模式需隔离环境）、会话超时与空闲清理、多实例隔离建议。以二进制、Homebrew 或 Go 源码方式分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在自有机器运行 Claude Code/Codex/OpenCode 并接入 Nairi，经 Slack/Discord 派发任务
- 自动完成分支、提交、push 与 PR 打开，支持最多 5 个仓库与 git worktree 并发
- secure/bypass 两种权限模式，bypass 附带明确的安全警告
- 会话超时、空闲回收、日志轮转与容器化部署说明

## 适用场景

- 团队从 Slack 给自托管编码 agent 派发仓库任务并收取 PR
- 在自己的电脑上以安全模式跑 agent 而不放开权限
- 在一台服务器上隔离运行多个 agent 实例处理多个仓库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: nairid is the agent daemon of the Nairi platform. It runs a coding agent (Claude Code, Codex or OpenCode) on your ow
> L104:   --agent=[claude|codex|opencode]   Coding agent to run (default: claude)

## 星数曲线

```mermaid
xychart-beta
    title "nairiai/nairid 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `84d8606ca0c1` · [字段定义](../../DATASET.md)*
