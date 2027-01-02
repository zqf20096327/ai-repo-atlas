# rohitxsh/hermes-hive-ops

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rohitxsh/hermes-hive-ops) · 个人维护

**把 Hermes Agent 部署成常驻多 agent 团队的运维套件**

一套面向 Hermes Agent 的运维工具集：通过安装脚本把原生 Hermes 部署为 Linux VM 上常驻的 agent 团队，多个 profile 走 Discord 网关、自修复 Kanban 卡片、集中管理的共享规则插件、定时维护任务、带策略的审批与记忆机制。包含针对 Hermes v1.1.2 的补丁集（幂等、带 --check 与备份）、每日自检脚本、systemd-creds 封存密钥，以及 Claude Code、Codex CLI 等开发工具的安装组件。要求 Linux + systemd、Python 3.12+、git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幂等安装器，每步可单独运行并保留 *.bak-kit 备份
- 针对 Hermes 自身的补丁集，支持 --check/--test 并对照上游 PR
- 每日自检脚本 agent-health.sh 报告配置漂移与补丁失效
- systemd-creds 封存密钥，文件中不存明文

## 适用场景

- 在一台 Linux VM 上把 Hermes Agent 运行为常驻多 agent 团队
- 用 Discord 作为多个 agent profile 的统一入口
- 维护 Hermes 升级后仍可用的补丁与自检流程

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **An opinionated operations kit for Hermes Agent.** It turns a vanilla
> L10: Hermes install into an always-on team of agents on a small Linux VM: several profiles behind one gateway (Discord),
> L19: **Requirements.** Linux with systemd; Hermes Agent v1.1.2 installed in `~/.hermes`; Python 3.12+ and git;

## 星数曲线

```mermaid
xychart-beta
    title "rohitxsh/hermes-hive-ops 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 45
    line [3, 10, 23, 37, 42, 42]
```

2026-12-05 3 → 2027-01-02 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `65f3f492087f` · [字段定义](../../DATASET.md)*
