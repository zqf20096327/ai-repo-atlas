# nikolai-vysotskyi/trace-mcp

⭐ 224 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**给 AI 编码代理建代码图谱的 MCP 服务器，降低 token 消耗**

trace-mcp 一次性为代码库建立框架感知的依赖图谱，通过 MCP 协议提供给 Claude Code、Cursor、Codex 等代理客户端，使代理查询预计算的结构而非反复读取文件。提供 183 个工具、覆盖 81 种语言与 91 个框架集成，支持变更影响分析、决策记忆、跨会话检索，并可将 Obsidian/Logseq 等 markdown 笔记库作为同构图谱索引。另提供 oneshot 单次模型调用生成页面并校验补丁的功能，支持 macOS/Windows 安装包与 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 框架感知代码图谱：183 个工具、81 种语言、91 个框架集成
- 通过 MCP 服务预计算结构，README 报告 PR 审查输入 token 中位数从 13,595 降至 1,732
- oneshot 单次模型调用生成页面，隔离环境校验补丁后应用
- 同一引擎可索引 markdown 笔记库（Obsidian/Logseq），wikilink/标签成为图谱边

## 适用场景

- 让编码代理回答'改这个模型会影响什么'时减少文件读取
- 为 PR 审查准备精简的代码上下文
- 把架构决策记录关联到代码符号供代理检索
- 索引 Obsidian/Logseq 笔记库供代理查询反向链接与改名影响

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L5:  WORKS WITH &nbsp;&middot;&nbsp; Claude Code &nbsp;&middot;&nbsp; Cursor &nbsp;&middot;&nbsp; Codex &nbsp;&middot;&n
> L101: trace-mcp builds a framework-aware graph of your codebase **once**, then serves it through MCP so the agent reason
> L76: npm install -g trace-mcp   # MCP server, no app

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 202 --> 226
    line [204, 206, 205, 209, 210, 211, 216, 218, 219, 223, 224, 224]
```

2026-11-25 204 → 2027-01-02 224（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `283bf09ad26e` · [字段定义](../../DATASET.md)*
