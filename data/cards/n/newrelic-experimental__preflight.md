# newrelic-experimental/preflight

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/newrelic-experimental/preflight) · [官网](https://newrelic-experimental.github.io/preflight/) · 组织维护

**给 AI 编码助手做成本追踪与效率观测的本地工具**

面向 agentic coding 的观测工具：捕获 AI 编码助手的工具调用、文件读写与命令执行，输出会话/日/周的美元成本、按模型与缓存的分解、0–100 效率评分、反模式检测与周度报告。默认本地模式，数据不出机器，提供 localhost:7777 实时仪表盘；可选接入 New Relic 账户获得团队聚合、告警与跨会话历史，并提供 8 个预置仪表盘。通过 hooks + MCP server 接入各 AI 工具，覆盖程度因平台而异。README 明确其信号不衡量开发者生产力，ROI 估算基于固定假设。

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

- 本地优先：默认数据不出本机，localhost:7777 离线实时仪表盘
- 成本追踪：按会话/日/周、按模型与缓存的 USD 分解、预算告警与月度预测
- 效率评分与反模式检测：重读、盲改、卡循环，附个人化建议与周报
- 可选 New Relic 接入：8 个预置仪表盘、告警与团队聚合视图

## 适用场景

- 追踪团队使用 AI 编码助手的模型开销与预算
- 发现 AI 会话中的反模式（重读文件、盲改、循环）并优化工作流
- 工程管理者查看各平台（Claude Code/Cursor/Windsurf 等）的使用与成本对比
- 审计敏感文件访问记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **Preflight is observability for agentic coding** — the actions, cost, and efficiency of your AI coding assistant a
> L18: **Local-first by design.** Preflight runs entirely on your machine and sends your data nowhere by default. A live d

## 星数曲线

```mermaid
xychart-beta
    title "newrelic-experimental/preflight 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 71, 72]
```

2026-11-19 67 → 2026-12-18 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d334fe84343d` · [字段定义](../../DATASET.md)*
