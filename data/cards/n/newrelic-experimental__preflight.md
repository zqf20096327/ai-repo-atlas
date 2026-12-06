# newrelic-experimental/preflight

⭐ 69 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/newrelic-experimental/preflight) · [官网](https://newrelic-experimental.github.io/preflight/) · 组织维护

**AI 编码助手的本地可观测工具：追踪成本与效率**

以 npm 包与 Homebrew 安装的形式为 AI 编码助手提供可观测能力：通过 hooks 与 MCP server 捕获文件读取、编辑、命令执行等工具调用，统计按会话/日/周的费用与模型级缓存用量，计算 0–100 效率评分并检测重读、盲改、卡循环等反模式。默认本地运行，数据不上传，提供 localhost:7777 实时仪表盘；可选接入 New Relic 账户以获得团队汇总、告警与跨会话历史。要求 Node.js v22+，不支持开发者生产力度量。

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

- 通过 hooks 与 MCP server 自动捕获 AI 助手的每次工具调用
- USD 费用追踪、模型/缓存分解、预算告警与月度消耗预测
- 0–100 效率评分、反模式检测与每周教练报告
- 本地优先：localhost:7777 离线仪表盘，New Relic 接入可选

## 适用场景

- 追踪 Claude Code、Cursor 等助手的使用费用与燃烧率
- 发现 AI 工作流中的重读、盲改与卡循环等反模式
- 团队层面汇总各成员的 AI 成本与使用情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **Preflight is observability for agentic coding** — the actions, cost, and efficiency of your AI coding assistant a
> L18: **Local-first by design.** Preflight runs entirely on your machine and sends your data nowhere by default. A live d

## 星数曲线

```mermaid
xychart-beta
    title "newrelic-experimental/preflight 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 64 --> 70
    line [65, 67, 68, 69, 69]
```

2026-11-06 65 → 2026-12-06 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9db0673fa1a6` · [字段定义](../../DATASET.md)*
