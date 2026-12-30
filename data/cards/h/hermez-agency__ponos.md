# hermez-agency/ponos

⭐ 118 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hermez-agency/ponos) · [官网](https://the-ponos.app) · 组织维护

**在本地看板上用 Claude Code 跑工单，产出 PR、文稿或发布**

Ponos 是围绕 Claude Code 的任务执行层：用户在本地看板写工单，守护进程按优先级与并发上限调度会话，每个工单在独立 git worktree 中运行，完成后再交回用户验证才合并或发布。支持代码、写作、外部操作、发布、诊断五种工单类型；凭据经 AES-256-GCM 加密的 vault 保管；可选接入 GitHub、Telegram、Slack、OpenRouter。安装脚本一键安装，也可 Docker/Dokploy 部署；要求 Python ≥3.11、git 与 Claude Code。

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

- 工单在独立 git worktree 中运行，验证前不合并、不发布
- 五种工单类型：代码 PR、文稿、外部操作、发布、诊断
- Telegram/Slack 一词回复决策；凭据以 AES-256-GCM vault 加密
- 控制台为 127.0.0.1 本地 Web 界面，另有桌面应用

## 适用场景

- 把日常开发任务写成工单，自动产出 pull request
- 自动化撰写新闻稿或社媒发布内容，发布前人工确认
- 外部操作（如 DNS 配置）由浏览器代执行并记录变更
- 排程任务按依赖关系自动链式执行

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L40: **A harness around Claude Code that runs your tasks on
> L115: Ponos needs Claude Code and nothing else. Each of these is one more token in the settings,
> L148: It needs Linux, macOS or Windows through WSL (three steps; without systemd, the daemon then runs in the background

## 星数曲线

```mermaid
xychart-beta
    title "hermez-agency/ponos 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 97 --> 121
    line [104, 101, 100, 99, 119, 118, 118]
```

2026-12-23 104 → 2026-12-30 118（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4614fc21ee17` · [字段定义](../../DATASET.md)*
