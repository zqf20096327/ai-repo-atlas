# hugimuni-labs/brnrd

⭐ 18 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hugimuni-labs/brnrd) · [官网](https://brnrd.dev) · 组织维护

**让 CLI 编码代理常驻本机、可从聊天软件远程驱动的持久化守护层**

brnrd 不是编码代理本身，而是在用户自己的 Mac/Linux 机器上运行已登录的 CLI 代理（Claude Code、Codex、Grok Build、Mistral Vibe），为其提供驻留环境：每个任务一个线程，多任务并行，成果以 PR、文件或书面回答返回，过程记录保存在用户自己的 git 仓库中。用户可从 Telegram、WhatsApp、GitHub 或网页板发起任务；代理上下文满时写盘交接，等待 CI/PR 回复时挂起而非轮询，并按各 CLI 的配额窗口调度工作。需 Python 3.10+、git 和至少一个已登录的代理 CLI；自托管安装无需账号，托管通道按 brnrd.dev 定价收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 CLI 代理常驻运行，任务按线程组织，结果以 PR/文件/回答交付
- 内存以纯 markdown 存于 git，会话间与代理间可交接（loom 传递线程）
- 从 Telegram/WhatsApp/GitHub/网页板远程下达与纠正任务
- 读取各 CLI 配额窗口并按其节奏调度，附 plan-check 配额检查命令

## 适用场景

- 外出时让本机代理持续完成多个编码任务并回传 PR
- 在手机上通过 Telegram/WhatsApp 远程指挥代理改代码
- 核查已订阅的代理套餐配额可能闲置多少

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: brnrd is **not another coding agent.** It runs the ones you chose, on your Mac
> L60: You need git and at least one signed-in agent CLI on PATH: Claude Code (<code>claude</code>), Codex (<code>codex</c

## 星数曲线

```mermaid
xychart-beta
    title "hugimuni-labs/brnrd 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-02 15 → 2026-12-31 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `11f7d17dcbc9` · [字段定义](../../DATASET.md)*
