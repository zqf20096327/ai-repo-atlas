# antonbabenko/deliberation

⭐ 196 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/antonbabenko/deliberation) · [官网](https://usedeliberation.com/) · 个人维护

**为 coding agent 提供跨厂商模型第二意见与共识仲裁的 MCP 服务器**

一个 MCP 服务器与 Claude Code 插件：将同一计划、diff 或设计发送给 GPT、Gemini、Grok、本地模型及 OpenRouter 上的 400+ 模型，收集独立评审意见并产出单一裁决。机制上含盲评（宿主 agent 先记录自己的结论）、法定人数收敛（consensus.quorumFloor）、异议留存于报告，最终决定权保留给人类。内置 8 个领域专家角色、8 个主机的安装路径、本地只读仪表盘与按模型价值分析的 drop-candidate 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商仲裁：外部评审全部同意才收敛，异议保留在报告中
- 盲评机制：宿主 agent 在看到评审团前先记录自身结论
- 8 个领域专家角色，双模式（只读分析/写入实现）
- 内置分析器报告每模型延迟、token 与意见一致率，标记 drop 候选

## 适用场景

- 提交 diff 前让多个厂商模型独立审查 bug 与安全问题
- 让三个模型互相批评，用分歧矩阵定位真正优先修复项
- 通过仪表盘跟踪各模型可用性与超时配置调优

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: Deliberation is an MCP server and Claude Code plugin. In `/consensus`, your agent records its own verdict before it
> L83: It is not tied to Claude Code. The same MCP server runs on any MCP host, and Codex, Cursor,
> L88: You can use any subset of the providers. Deliberation detects which are configured and routes

## 星数曲线

```mermaid
xychart-beta
    title "antonbabenko/deliberation 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 181 --> 197
    line [182, 183, 184, 186, 187, 188, 189, 190, 191, 192, 193, 196, 196]
```

2026-11-12 182 → 2026-12-11 196（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `11afdac1a484` · [字段定义](../../DATASET.md)*
