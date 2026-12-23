# newrelic-experimental/preflight

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/newrelic-experimental/preflight) · [官网](https://newrelic-experimental.github.io/preflight/) · 组织维护

**为 AI 编码助手提供成本、效率与反模式观测的本地工具**

Preflight 以 hooks 与 MCP server 方式接入 AI 编码助手，自动捕获工具调用，统计会话/日/周的美元成本、按模型与缓存拆分、预算告警与月度开销预测；对任务计算 0–100 效率分，检测重复读取、盲改、卡死循环等反模式并生成周报。本地仪表盘运行在 localhost:7777，默认数据不出本机；可选连接 New Relic 账户获得团队聚合、告警与 9 个预置仪表盘。运行要求 Node.js 22+，支持 npm、Homebrew、源码及 Claude Code 插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获文件读取、编辑、命令、搜索等每类工具调用
- USD 成本追踪、按模型/缓存拆分、预算告警与开销预测
- 效率评分与反模式检测（重读、盲改、卡死循环）
- 本地仪表盘 localhost:7777 离线可用，New Relic 为可选云模式

## 适用场景

- 追踪自己使用 AI 编码助手的成本与用量
- 团队汇总多个开发者的 AI 使用与花费
- 审查助手是否陷入重复读取或卡死循环等低效模式
- 审计敏感文件访问记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **Preflight is observability for agentic coding** — the actions, cost, and efficiency of your AI coding assistant a
> L123: ## Works With
> L173: - **Node.js v22 or higher** (get it or use nvm)

## 星数曲线

```mermaid
xychart-beta
    title "newrelic-experimental/preflight 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 71, 72, 72]
```

2026-11-24 67 → 2026-12-23 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `672693591022` · [字段定义](../../DATASET.md)*
