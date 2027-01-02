# hermez-agency/ponos

⭐ 118 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hermez-agency/ponos) · [官网](https://the-ponos.app) · 组织维护

**让 Claude Code 看板工单自动出活的本地任务执行器**

Ponos 是围绕 Claude Code 的本地任务执行框架：用户在自带看板写工单，由 Claude Code 会话在独立 git worktree 中完成代码、写作、外部操作、发布与诊断五类任务，回传 PR 或文本，经用户确认后才合并或发布。所有进程运行在本机，控制台监听 127.0.0.1；可选接入 GitHub、Telegram、Slack、OpenRouter。需已装 Claude Code 与 git；密钥以 AES-256-GCM 加密存储于本地 vault。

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

- 五种工单类型（代码/写作/外部操作/发布/诊断），无类型工单先分类再运行
- 每张工单在一次性 git worktree 中执行，验证后才合并或发布
- Playwright 驱动的项目专属 Chromium 执行外部操作，密码不进模型
- 安装脚本自带 Node，检测 git 与 Claude Code 并引导补装

## 适用场景

- 把日常开发任务写成工单，自动产出 PR 再人工验证合并
- 批量处理写作、发布类事务，结果回填到工单
- 通过 Telegram/Slack 用一个词回复工单中的决策请求
- 在个人服务器上用 Docker 部署，仅经 tailnet 访问

## 场景标签

`浏览器自动化` `编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: **A harness around Claude Code that runs your tasks on
> L107: Everything runs on your machine; the board, GitHub and your channel are the only things it
> L114: Ponos needs Claude Code and nothing else. Each of these is one more token in the settings,

## 星数曲线

```mermaid
xychart-beta
    title "hermez-agency/ponos 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 97 --> 121
    line [104, 101, 100, 99, 119, 118, 117, 117]
```

2026-12-23 104 → 2027-01-02 117（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b5d51b0cf07a` · [字段定义](../../DATASET.md)*
