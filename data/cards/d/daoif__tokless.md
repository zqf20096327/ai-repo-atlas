# daoif/tokless

⭐ 103 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/daoif/tokless) · [官网](https://www.npmjs.com/package/tokless) · 个人维护 · 中文 README

**为 AI 编程 Agent 省减 Token 消耗的 CLI 套件**

纯 Node.js（>=18）零外部依赖的 CLI 套件，挂载到 Antigravity、Claude Code、Codex CLI 等 AI 编程 Agent 宿主。核心机制：毫秒级提取函数/类/类型定义与行号骨架及按符号跨目录切片，减少整文件盲读；离线解析本地会话账单定位高消耗步骤与缓存断层；审计闲置 MCP 与规则开销。README 给出 A/B 对比数据（Token 净省 53.2%）。支持 npx 一键安装或 npm 全局安装后手动配置规则文件。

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

- 零外部依赖 AST 骨架提取与 [L起-L止] 行号切片，支持 JS/TS、Python、Go、Rust、Java 等多种语言
- 可选 PreToolUse 盲读护栏：对超 800 行无行号盲读返回骨架
- 0 模型 Token 离线审计本地会话账单，定位 Top 消耗步骤与 Prefix Cache 断层
- 自动检测并挂载本机 Antigravity / Claude Code / Codex CLI，支持一键卸载还原

## 适用场景

- AI 编程工具消耗周额度过快时降低上下文读取开销
- 排查会话账单中最烧钱的步骤与缓存断层
- 给 Cursor / Windsurf 等非原生宿主手动追加省流规则

## 场景标签

 · 领域:开发工具/AI 编程辅助

## 证据(README 行号)

> L13: `tokless` 是面向主流 AI 编程 Agent（原生一键挂载 **Google Antigravity**、**Claude Code**、**Codex CLI**，通用支持 Cursor / Windsurf / Cl
> L15: 1. **防盲读省探索（`tokless skeleton` / `tokless slice`）**：IDE 的 `@Codebase` 只管找到文件，不管怎么读；AI 拿到文件名后常把上千行源码整份塞进上下文，在多步循环中引发
> L17: 3. **查真账捉黑洞（`tokless audit`）**：0 模型 Token 离线解剖本地会话账单，一眼定位最烧钱的 Top 5 步骤、跨模型切换/闲置引起的 Prefix Cache 断层，并自动体检项目规则、MCP 空载

## 星数曲线

```mermaid
xychart-beta
    title "daoif/tokless 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 4 --> 112
    line [13, 27, 41, 61, 67, 68, 73, 78, 82, 86, 88, 89, 94, 96, 97, 102, 103]
```

2026-11-22 13 → 2026-12-17 103（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5766589c3a94` · [字段定义](../../DATASET.md)*
