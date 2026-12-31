# PyModel/antigravity-mcp

⭐ 176 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 个人维护

**将 Pi/OpenCode/Codex/Claude Code 等 agent 接入 Antigravity 模型的 MCP 桥**

本产品是一个本地 MCP stdio 服务器，把支持 MCP 的编程 agent（Pi、OpenCode、Codex、Claude Code 等）通过 Antigravity CLI（agy）委托到 Gemini 系模型执行研究、代码审查与实现任务。机制上提供模型 ID 解析、会话保持、用量与部分失败报告、响应大小上限、follow_up 续聊，并支持 Claude Code 插件与 /agy 实时监控面板。限制：依赖已认证的 agy CLI，Windows 为实验性支持，模型可用性随账户计划与地区变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP stdio 将四类编程 agent 委托到 Antigravity/Gemini 模型
- 模型路由：Gemini 4 优先链 + 遗留回退，可按 effort 等级固定具体模型 ID
- 可恢复会话：follow_up 续聊，响应大小由 AGY_MAX_OUTPUT_CHARS 上限控制
- 提供 Claude Code 原生插件与 /agy 实时监控面板，支持 marketplace 自动更新

## 适用场景

- 让 Claude Code/Codex 等宿主调用 Gemini 模型做代码审查与实现
- 在保留宿主原有模型与工作流的前提下委托部分任务给 Antigravity
- 大型源码材料的委托分析，宿主只接收有界摘要结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L20: Choose Gemini 4 Neon or another model in your account's live inventory. The bridge resolves model IDs, preserves co
> L116: 2. Antigravity MCP resolves the selected model against `agy models` and runs the task in an AGY conversation.

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 191
    line [17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170, 171, 172, 173, 176, 176]
```

2026-12-02 17 → 2026-12-31 176（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dd35f9e661da` · [字段定义](../../DATASET.md)*
