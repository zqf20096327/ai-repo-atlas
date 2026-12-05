# daoif/tokless

⭐ 86 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/daoif/tokless) · [官网](https://www.npmjs.com/package/tokless) · 个人维护 · 中文 README

**为 AI 编程 Agent 省流与账单透视的零依赖 CLI 套件**

tokless 是挂在 Antigravity、Claude Code、Codex CLI 等编程 Agent 上的 Node.js CLI（>=18，零外部依赖）：skeleton/slice 用 AST 提取函数/类/类型定义与行号骨架并按符号切片，减少整文件盲读；audit 离线解析本地会话账单，定位 Top 5 花费步骤、缓存断层与闲置 MCP；install 自动检测宿主并挂载技能与规则，可选 PreToolUse 盲读护栏（>800 行无行号时返回骨架）。README 内附一次 Tauri/Rust/React 工程 A/B 对照数据，需 Node.js >= 18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AST 提取函数/类/类型骨架与 [L起-L止] 行号地图，支持 JS/TS、Python、Go、Rust、Java、C/C++ 等多语言
- tokless audit 离线解剖会话账单，定位最烧钱步骤与 Prefix Cache 断层
- npx tokless install 一键自动检测并挂载 Antigravity / Claude Code / Codex CLI
- 零外部依赖，仅基于 Node.js 标准库实现

## 适用场景

- AI 编程工具反复整文件读代码导致上下文膨胀时提取骨架按需切片
- 排查 AI 编程会话中 Token 与账单异常消耗的来源
- 给 Cursor / Windsurf 等非原生宿主适配省流规则

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L13: `tokless` 是面向主流 AI 编程 Agent（原生一键挂载 **Google Antigravity**、**Claude Code**、**Codex CLI**，通用支持 Cursor / Windsurf / Cl
> L17: 3. **查真账捉黑洞（`tokless audit`）**：0 模型 Token 离线解剖本地会话账单，一眼定位最烧钱的 Top 5 步骤、跨模型切换/闲置引起的 Prefix Cache 断层，并自动体检项目规则、MCP 空载

## 星数曲线

```mermaid
xychart-beta
    title "daoif/tokless 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 6 --> 93
    line [13, 27, 41, 61, 67, 68, 73, 78, 82, 86, 86]
```

2026-11-22 13 → 2026-12-05 86（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a6ea4502402a` · [字段定义](../../DATASET.md)*
