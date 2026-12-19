# daoif/tokless

⭐ 104 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/daoif/tokless) · [官网](https://www.npmjs.com/package/tokless) · 个人维护 · 中文 README

**为 AI 编程 Agent 削减 Token 消耗的 CLI 套件**

纯 Node.js（>=18）零外部依赖的命令行套件，面向主流 AI 编程 Agent。机制：以 AST 提取函数/类/类型定义与行号骨架，替代整份盲读大文件；可选 PreToolUse 护栏拦截超过 800 行的无行号盲读；离线解析本地会话账单定位高消耗步骤与 Prefix Cache 断层；审计并禁用闲置 MCP 以减少固定开销。通过 npx 安装后自动检测挂载已装宿主，支持一键卸载还原配置。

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

- AST 提取函数/类/类型定义与 [L起-L止] 行号骨架，支持跨目录按符号切片
- 可选 PreToolUse 盲读护栏：仅拦截 >800 行无行号读取，传行号放行
- 0 模型 Token 离线审计本地会话账单，定位 Top 5 消耗步骤与缓存断层
- 自动检测挂载 Antigravity / Claude Code / Codex CLI，一键卸载还原

## 适用场景

- AI 编程工具读取大文件导致上下文与费用膨胀时改用骨架与切片
- 会话结束后审计账单找出最烧钱的步骤
- 关闭闲置 MCP 服务减少每步固定 Token 开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: `tokless` 是面向主流 AI 编程 Agent（原生一键挂载 **Google Antigravity**、**Claude Code**、**Codex CLI**，通用支持 Cursor / Windsurf / Cl
> L17: 3. **查真账捉黑洞（`tokless audit`）**：0 模型 Token 离线解剖本地会话账单，一眼定位最烧钱的 Top 5 步骤、跨模型切换/闲置引起的 Prefix Cache 断层，并自动体检项目规则与 Lazy 

## 星数曲线

```mermaid
xychart-beta
    title "daoif/tokless 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 113
    line [13, 27, 41, 61, 67, 68, 73, 78, 82, 86, 88, 89, 94, 96, 97, 102, 103, 104, 104]
```

2026-11-22 13 → 2026-12-19 104（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7ecb5c860cf5` · [字段定义](../../DATASET.md)*
