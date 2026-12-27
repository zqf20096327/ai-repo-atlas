# PyModel/antigravity-mcp

⭐ 173 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**把 Pi/OpenCode/Codex/Claude Code 等编程代理接入 Antigravity 模型的 MCP 桥**

一个本地 MCP stdio 服务器，通过已认证的 Antigravity CLI（agy）把 Pi、OpenCode、Codex、Claude Code 等编程代理委托到账户可用的 Antigravity 模型（如 Gemini 4 Neon）上，用于研究、代码评审与实现。主机保留自身模型与工作流，被委托任务在 AGY 会话中运行；桥接器解析模型 ID、保存会话、上报用量与部分失败诊断、按 AGY_MAX_OUTPUT_CHARS 截断返回结果。依赖 Node.js 20+ 与已认证的 agy CLI；支持 macOS/Linux，Windows 为实验性。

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

- 通过 agy CLI 解析实时模型清单并按列表 ID 路由模型
- 会话保留与 follow_up 续接，支持纠正与追加提问
- 工具含 analyze_files、deep_search、delegate、set_model、agy_status
- 提供 Claude Code 原生插件与 /agy 实时监控面板

## 适用场景

- 让本地编程代理把研究、评审、实现任务委托给 Antigravity 模型
- 按账户实际可用清单选择并固定具体模型变体
- 在委托会话中处理大体积源码材料而主机只接收结论

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L112: 2. Antigravity MCP resolves the selected model against `agy models` and runs the task in an AGY conversation.
> L141: - macOS or Linux, with a coding-agent host that supports local MCP stdio (serves **MCP `2026-07-28`** with `server

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1 --> 187
    line [16, 17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170, 171, 172]
```

2026-11-28 16 → 2026-12-27 172（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ba259e07a0f3` · [字段定义](../../DATASET.md)*
