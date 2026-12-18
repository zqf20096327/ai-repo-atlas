# daoif/tokless

⭐ 104 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/daoif/tokless) · [官网](https://www.npmjs.com/package/tokless) · 个人维护 · 中文 README

**为 AI 编程 Agent 提供代码骨架提取与 Token 账单审计的 CLI 套件**

纯 Node.js（>=18）、零外部依赖的命令行工具，通过向 AI 编程 Agent 挂载技能与规则文件来减少大文件整读造成的 Token 消耗：提取函数/类/类型定义并生成带行号的代码骨架，支持按符号切片；离线解析本地会话账单定位高消耗步骤与缓存断层；审计项目中的 Lazy/Eager MCP 与常驻规则开销。通过 npx 或 npm 全局安装，自动检测宿主工具目录完成挂载，可一键卸载还原。README 附带一次同仓 A/B 实测数据表。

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

- 毫秒级提取函数/类/宏/类型定义并生成 [L起-L止] 行号骨架
- 按函数/类方法/章节名在单文件或跨目录切片
- 零模型 Token 离线审计本地会话账单，定位 Top 5 高消耗步骤
- 支持 JS/TS、Vue/Svelte、Python、Go、Rust、Java、Kotlin、C/C++、C#、Markdown 解析

## 适用场景

- AI 编程工具反复整读大文件导致 Token 额度消耗过快时做骨架化读取
- 排查本地会话中哪些步骤和 MCP 服务消耗了最多 Token
- 为 Cursor/Cline 等非原生宿主手动配置省流规则

## 场景标签

 · 领域:开发工具/LLM 使用成本优化

## 证据(README 行号)

> L13: `tokless` 是面向主流 AI 编程 Agent（原生一键挂载 **Google Antigravity**、**Claude Code**、**Codex CLI**，通用支持 Cursor / Windsurf / Cl
> L17: 3. **查真账捉黑洞（`tokless audit`）**：0 模型 Token 离线解剖本地会话账单，一眼定位最烧钱的 Top 5 步骤、跨模型切换/闲置引起的 Prefix Cache 断层，并自动体检项目规则与 Lazy 

## 星数曲线

```mermaid
xychart-beta
    title "daoif/tokless 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 113
    line [13, 27, 41, 61, 67, 68, 73, 78, 82, 86, 88, 89, 94, 96, 97, 102, 103, 104]
```

2026-11-22 13 → 2026-12-18 104（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `217daa75dbea` · [字段定义](../../DATASET.md)*
