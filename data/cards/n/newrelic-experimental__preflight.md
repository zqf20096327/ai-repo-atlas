# newrelic-experimental/preflight

⭐ 74 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/newrelic-experimental/preflight) · [官网](https://newrelic-experimental.github.io/preflight/) · 组织维护

**AI 编码助手的可观测工具：成本追踪、效率评分与反模式检测**

运行于本地的 AI 编码助手可观测工具：通过 hooks 与 MCP server 捕获 Claude Code、Cursor、Copilot 等工具的每一次工具调用，输出成本追踪（按会话/日/周、按模型与缓存分解）、0-100 效率评分、反模式检测（重读、盲改、死循环）及 localhost:7777 实时仪表盘。默认 local 模式不外发数据，可选连接 New Relic 账户获取团队聚合、告警与 9 个预建仪表盘。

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

- 本地优先，默认数据不出本机，离线实时仪表盘（localhost:7777）
- 成本追踪：按会话/日/周、按模型与缓存分解，含预算告警与月度消耗预测
- 效率评分与反模式检测（重读、盲编辑、卡死循环）
- 支持 20+ AI 编码工具，可选接入 New Relic 获 9 个预建仪表盘

## 适用场景

- 追踪个人使用 AI 编码助手的花费与预算预警
- 检测 AI 会话中的反模式并优化工作流
- 团队管理者查看各开发者的 AI 使用成本与效率聚合
- 审计敏感文件访问与 AI 工具调用记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **Preflight is observability for agentic coding** — the actions, cost, and efficiency of your AI coding assistant a
> L18: **Local-first by design.** Preflight runs entirely on your machine and sends your data nowhere by default. A live d
> L125: **Claude Code** • **Amazon Kiro** • **Amazon Q Developer CLI** (deprecated) • **Factory Droid** • **OpenAI Codex**

## 星数曲线

```mermaid
xychart-beta
    title "newrelic-experimental/preflight 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 66 --> 75
    line [67, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-12-02 67 → 2026-12-31 74（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ac6d68123b35` · [字段定义](../../DATASET.md)*
