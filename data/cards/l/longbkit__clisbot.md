# longbkit/clisbot

⭐ 146 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/longbkit/clisbot) · [官网](https://github.com/longbkit/clisbot) · 个人维护 · 中文 README

**运行编码 agent 的跨端工作台：桌面/手机/CLI 一处管理**

Clisbot 以本地 daemon 管理多个编码 agent，桌面、移动、Web 与 CLI 客户端连接同一 daemon；支持在独立 worktree 中并行运行多个 agent、跨 provider 的编排，以及创建具备角色、记忆与工具的自定义 bot 并组成群组协作。企业侧提供 Hub 管理的 Host 与访问控制。前提是至少安装并配置一个 agent CLI；软件源自 Paseo 与 OpenClaw 的代码基础，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行 agent：每个 agent 在独立 worktree 中运行，内置编排可互相调用
- 40+ agent 选项内置（Claude Code、Codex、Copilot、OpenCode 等）并可逐任务选模型
- 跨端覆盖：桌面、iOS/Android beta、Web、CLI 连接同一 daemon
- 自托管运行于本机开发环境，支持插件系统与端到端加密配对

## 适用场景

- 在桌面工作台中并行运行多个编码 agent 并审查其 diff
- 通过 Slack、Telegram 等渠道调度本机 agent 执行任务
- 团队托管 Host 并按成员分配可用的 provider 与模型
- 为不同角色（研究员、工程师、评审）创建 bot 群组协作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L87: Clisbot runs a local server called the daemon that manages your coding agents. Clients like the desktop app, mobile
> L43: - **Freedom to choose:** 40+ agent options: Claude Code, Codex, Copilot, OpenCode, Pi, Antigravity, and Muse Code a

## 星数曲线

```mermaid
xychart-beta
    title "longbkit/clisbot 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 133 --> 147
    line [134, 136, 137, 138, 139, 140, 142, 143, 144, 145, 144, 145, 146, 146]
```

2026-11-19 134 → 2026-12-18 146（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `52081a69a945` · [字段定义](../../DATASET.md)*
