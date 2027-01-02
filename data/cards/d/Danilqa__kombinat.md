# Danilqa/kombinat

⭐ 26 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Danilqa/kombinat) · [官网](https://kombinat.tech) · 个人维护

**在自有机器上按计划/Webhook 用 markdown 文件定时运行 AI 编码代理**

Kombinat 是一个常驻 daemon：从仓库中的 markdown 例程文件读取调度（cron）、轮询或 webhook 触发，在本机用 Claude Code、Codex 或任意 CLI 代理执行任务，复用用户已有的订阅而非 API 计费。提供浏览器/终端/PWA 仪表盘、运行记录与全文转录、重试与用量限额等待、多账号并行、链式例程与 git worktree 隔离。依赖 Node 24 与已登录的代理 CLI，无云端、无数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- markdown 文件定义例程，提交即生效，无需重启
- cron/定时/webhook/轮询四种触发方式，支持链式与并行多次运行
- 复用现有 Claude/Codex 订阅，支持多账号，自动等待用量限额重置
- 仪表盘与终端 TUI 监控：转录、token 开销、指标与收件箱

## 适用场景

- 夜间批量处理仓库 issue、修复 flaky 测试与死代码
- 监控生产环境并在网站变化或出现事件时自动通知
- 按 webhook 对 Linear/GitHub 新事项逐一启动代理处理
- 把多个例程串成流程：修 issue→审 PR→起草发布说明

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: > 🏃‍♀️ Run AI agents on a schedule or webhook, from markdown files in your repo. On your Mac or Linux machine, with 
> L9:  Schedules, polls, webhooks and workflows start routines that Kombinat runs with Claude or Codex on your machine, in
> L15: - **Any agent.** Claude Code, Codex or any other CLI.

## 星数曲线

```mermaid
xychart-beta
    title "Danilqa/kombinat 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-12-04 21 → 2027-01-02 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2f7bcc64f4d1` · [字段定义](../../DATASET.md)*
