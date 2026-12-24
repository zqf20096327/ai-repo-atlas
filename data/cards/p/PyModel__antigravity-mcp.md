# PyModel/antigravity-mcp

⭐ 170 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**MCP 桥接：让编码 agent 通过 Antigravity CLI 委派任务给 Gemini 模型**

一个 MCP stdio 服务器，将 Pi、OpenCode、Codex、Claude Code 等本地宿主连接到 Antigravity CLI（agy），把研究、代码审查、实现类任务委派给账户库存中的 Gemini 4 系列等模型。机制包括：模型 ID 针对实时 `agy models` 清单解析、会话保持与 follow_up 续聊、用量上报与部分失败诊断、输出字符上限。要求 macOS/Linux（Windows 实验性）、Node.js 20+、已认证的 agy 1.5.22+。为独立维护的 Antigravity 集成，模型可用性与计费随 Google 账户计划而定。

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

- 通过 MCP stdio 将四个编码 agent 宿主接入 Antigravity 模型
- 模型路由：Gemini 4 优先、legacy 回退链，或 set_model 固定变体
- 会话保持与 follow_up 续聊，返回用量与未完成结果诊断
- 提供 Claude Code 原生插件与 /agy 实时监视面板

## 适用场景

- 在 Claude Code / Codex 等宿主中把子任务委派给 Gemini 模型
- 利用订阅计划内的 Antigravity 模型库存执行代码审查与研究
- 需要跨多次对话保留上下文的长任务委派

## 场景标签

`模型网关` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L18: Choose Gemini 4 Neon or another model in your account's live inventory. The bridge resolves model IDs, preserves co
> L112: 2. Antigravity MCP resolves the selected model against `agy models` and runs the task in an AGY conversation.

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 185
    line [15, 16, 17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170]
```

2026-11-25 15 → 2026-12-24 170（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `78ba0ff27a8f` · [字段定义](../../DATASET.md)*
