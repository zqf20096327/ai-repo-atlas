# badhope/spark

⭐ 39 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/badhope/spark) · [官网](https://badhope.github.io/spark/) · 个人维护 · 中文 README

**面向开发者的跨端自托管编码 Agent，浏览器即执行面**

Spark 将浏览器、桌面、CLI/TUI、IDE/ACP、手机与 HTTP API 收拢到同一个 AgentLoop，共享审批、沙箱、规则与账本。浏览器自动化基于 Playwright 提供 24 个 browser_* 工具；写入须经审批、沙箱与通配规则三层收窄，每轮快照工作区可回滚。Autopilot 以 build/repair/audit/done 状态机自动执行任务并持久化每轮状态；手机通过二维码配对远程审批。MIT 许可，可自托管，支持任意 OpenAI 兼容端点与回退模型链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个入口共享同一 AgentLoop、审批、沙箱与回滚账本
- Playwright 驱动的 24 个 browser_* 工具与按域名 allow/read/prompt/deny 规则
- Autopilot 四阶段状态机，--resume/--max-cost-usd 等参数约束无人值守运行
- OS 级沙箱：bwrap/Job Objects/sandbox-exec 按平台启用

## 适用场景

- 让 Agent 在真实仓库里改代码、跑测试并逐步提交
- 浏览器自动化任务配合登录态与敏感站点二次确认
- 手机扫码远程审批桌面上的 Agent 写入操作
- 通过 spark exec 的 NDJSON 输出接入 CI/队列

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Spark is not a chat box bolted onto an editor. It folds the browser, terminal, desktop, IDE, phone and API into one
> L35: Web, desktop, CLI/TUI, IDE/ACP, phone and HTTP API share the same `AgentLoop`, approvals, sandbox, rollback and led
> L53: MIT licensed. Providers, tools, MCP servers, Skills, slash commands, plugins, themes and workflows are replaceable,

## 星数曲线

```mermaid
xychart-beta
    title "badhope/spark 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07"]
    y-axis "stars" 20 --> 40
    line [21, 25, 29, 31, 30, 38, 39, 39]
```

2026-11-07 21 → 2026-12-07 39（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9f3c236b906` · [字段定义](../../DATASET.md)*
