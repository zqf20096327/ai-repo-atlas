# paperclipai/paperclip

⭐ 124,751 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/paperclipai/paperclip) · [官网](https://paperclip.ing) · 组织维护

**团队协作管理 AI agent 的编排服务器与控制面板**

开源的 AI agent 编排应用，由 Node.js 服务器与 React UI 组成：接入多种 agent 运行时（Claude Code、Codex、Cursor、Gemini CLI 等），为每个 agent 分配目标、角色、权限与预算，提供任务工单线程、审批门禁、心跳调度、成本跟踪与组织架构。支持多组织隔离、技能工作室、定时例程、共享连接与移动端管理，通过适配器、自定义进程与 HTTP 端点扩展接入的 agent 类型。MIT 许可，另提供 Paperclip Cloud 候补名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 29,217 位贡献者
- 涨星:近 1 天 **+610**(自 20261016 起算)
- 安装:npm 包 `paperclipai@latest` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- Bring Your Own Agent：支持任意可接收心跳的 agent 运行时
- 任务原子签出与执行锁、审批门禁与配置版本回滚
- 公司/agent/项目三级预算与花费阈值告警、自动暂停
- 技能工作室与共享技能库、定时例程与 API/webhook 触发

## 适用场景

- 将多个不同 agent（OpenClaw、Codex、Claude、Cursor）协调到同一目标
- 全天候自主运行 agent 并随时审计其工作与介入
- 跟踪 agent 开销并强制执行预算上限
- 从手机监控与管理多组织 agent 业务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: Open-source orchestration for teams of AI agents.
> L27: Paperclip is a Node.js server and React UI that orchestrates a team of AI agents to run a business. Bring your own 

## 星数曲线

```mermaid
xychart-beta
    title "paperclipai/paperclip 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 117172 --> 125440
    line [117861, 118189, 118513, 118841, 119163, 119502, 119716, 119962, 120279, 120765, 121001, 121200, 121375, 121649, 122042, 122248, 122643, 122890, 123073, 123270, 123533, 123736, 123932, 124147, 124352, 124552, 124751]
```

2026-11-29 117,861 → 2026-12-28 124,751（+6,890）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `962997af6e38` · [字段定义](../../DATASET.md)*
