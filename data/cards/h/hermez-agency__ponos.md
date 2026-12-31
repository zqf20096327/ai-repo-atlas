# hermez-agency/ponos

⭐ 117 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hermez-agency/ponos) · [官网](https://the-ponos.app) · 组织维护

**在本地用 Claude Code 执行看板工单的任务执行器**

围绕 Claude Code 的任务执行器：用户在本地控制台看板写工单，Ponos 在本机以独立 git worktree 运行会话，产出拉取请求、文稿、外部操作或发布内容，经用户确认（Validated）后才合并或发布。支持五种工单类型、定时触发、工单依赖链、AES-256-GCM 加密凭据库、Playwright 驱动的本地浏览器执行外部操作，可选接入 GitHub、Telegram、Slack、OpenRouter。提供桌面应用与 Docker 部署，MIT 许可，由 Hermez 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单在独立 git worktree 中执行，本机 checkout 不被触碰
- 五种工单类型（代码/写作/外部操作/发布/诊断），无类型时由小模型分类
- 凭据以 AES-256-GCM 加密存储于 Vault，模型不可见密码
- 可选接入 GitHub、Telegram、Slack、OpenRouter，均非必需

## 适用场景

- 把代码工单丢上看板，回来审查并合并拉取请求
- 用手机通过 Telegram 一个词回复工单的决策问题
- 让工单在浏览器中完成 DNS 配置等外部操作，有疑虑即暂停
- 本地控制台同时开多个 Claude Code 会话并行处理任务

## 场景标签

`编码 Agent` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: **A harness around Claude Code that runs your tasks on
> L114: Ponos needs Claude Code and nothing else. Each of these is one more token in the settings,
> L147: It needs Linux, macOS or Windows through WSL (three steps; without systemd, the daemon then runs in the background

## 星数曲线

```mermaid
xychart-beta
    title "hermez-agency/ponos 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 97 --> 121
    line [104, 101, 100, 99, 119, 118, 117]
```

2026-12-23 104 → 2026-12-31 117（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a5351f36ec70` · [字段定义](../../DATASET.md)*
