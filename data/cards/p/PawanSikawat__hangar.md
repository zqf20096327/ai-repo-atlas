# PawanSikawat/hangar

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PawanSikawat/hangar) · [官网](https://pawansikawat.github.io/hangar/) · 个人维护

**为 AI 编码代理提供本地优先的定时自动化控制平面**

运行于 Mac/Linux 的本地控制平面，调度并追踪用户已有的 AI 工具（Claude Code、Codex、Antigravity）的定时与事件触发运行。核心机制：按 automation.yaml 定义限制每次运行可用的程序、目录、主机与连接器级别；对外动作以草稿形式进入 Inbox 由用户批准或拒绝；含提示注入检测 tripwire、从用户决策中学习的规则、哈希链审计日志与 Web UI/CLI。运行需一个已登录并通过安全检查的 AI 工具，离线 demo 无需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次运行的沙箱边界先经 Verify safety 实测探测，而非仅假设
- 代理只产出草稿，对外发送/发布须经 Inbox 审批，凭据不进入运行环境
- 针对不可信输入的 tripwire 依据运行实际行为判定，命中即暂扣草稿
- 定义、运行记录、决策均以本地文件与 SQLite 存储，可纳入 git

## 适用场景

- 每周定时总结开启的 pull request 并起草团队周报待我批准
- 让代理监听邮件列表/收件箱并草拟回复，发出前由我把关
- 让代理读取 PR、issue 等不可信输入时限制其外发能力

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Hangar is a local-first control plane for agentic automations, running on your Mac or Linux machine. It schedules an
> L33:  - Before a tool version runs anything, *Verify safety* probes that sandbox for real: a write outside the run, a se

## 星数曲线

```mermaid
xychart-beta
    title "PawanSikawat/hangar 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-23 4 → 2026-12-28 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3adf47fa8459` · [字段定义](../../DATASET.md)*
