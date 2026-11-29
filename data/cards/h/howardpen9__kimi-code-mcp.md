# howardpen9/kimi-code-mcp

⭐ 63 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/howardpen9/kimi-code-mcp) · [官网](https://github.com/howardpen9/kimi-code-mcp#readme) · 个人维护 · 中文 README

**把 Claude Code 的批量代码阅读委托给 Kimi Code 的 MCP server**

一个 MCP server，在 Claude Code 与 Kimi Code CLI 之间架桥：Claude 作为编排方，通过 kimi_analyze 等工具把大规模代码库阅读、RFC 摘要、提交交叉核对类任务委托给 Kimi（默认模型 k3），结果以结构化响应返回。提供 8 个工具，分两类后端：kimi_query/kimi_verify 走直连 API（仅需 API key），kimi_analyze/kimi_resume 需本地安装 Kimi CLI 并登录。默认通过 stdio 传输，可按项目或用户级配置。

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

## 能力要点

- 提供 8 个 MCP 工具，分 API 直连与本地 CLI 两种后端
- kimi_analyze 从磁盘读取代码库，kimi_resume 可续接有状态会话
- 默认模型 k3，可用工具参数或 KIMICODE_MODEL/KIMI_MODEL 覆盖
- kimi_status 分别报告 API 配置与 CLI 安装/登录状态

## 适用场景

- 让 Claude 分析大型代码库时减少其侧 token 消耗
- 用另一个模型对 diff/代码做独立交叉核验
- 续接已有 Kimi CLI 会话深入分析

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Delegate codebase analysis from Claude to Kimi Code (default model `k3`, CLI alias `kimi-code/k3`) — cut Claude-si
> L60: 1. **Claude calls the `kimi_analyze` tool** when a task needs bulk codebase reading.
> L73: The server reaches Kimi two different ways, and **each tool uses the one that fits its job**. Knowing which is whic

## 星数曲线

```mermaid
xychart-beta
    title "howardpen9/kimi-code-mcp 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 60 --> 64
    line [61, 62, 61, 63, 63]
```

2026-10-27 61 → 2026-11-29 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02e4c24aeb4a` · [字段定义](../../DATASET.md)*
