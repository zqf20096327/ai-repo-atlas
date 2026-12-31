# mehmetdemircs/RepoSpend

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/mehmetdemircs/RepoSpend) · [官网](https://repospend.com) · 个人维护

**本地仪表盘：按仓库/会话/模型追踪 AI 编码工具的 token 用量与花费**

以 npm CLI 形式运行的本地优先用量统计工具：扫描 Codex、Claude Code、GitHub Copilot、Gemini CLI、Antigravity、OpenCode 等编码客户端留在本地的日志与数据库，按 Git 仓库、会话、模型与命令聚合 token 数，并按 API 费率估算成本。提供 localhost 浏览器仪表盘、周报 Markdown 导出、费率对比（Cost lab）、账户配额查询（Capacity）与诊断命令。无遥测、无账号、不读取远端；金额为估算，订阅账单不可由其判定。支持 Node.js 22.12+（推荐 24）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 6 个编码客户端本地日志并按 Git 仓库聚合 token 与估算成本
- Cost lab 以相同 token 记录对比不同模型费率
- Capacity 通过已登录工具读取账户限额与重置时间
- 本地运行无遥测，支持 Markdown/JSON/CSV 导出

## 适用场景

- 排查某个仓库本周 token 用量激增来自哪些会话与命令
- 比较不同模型在同一批请求下的费率差异
- 查看 Codex/Claude Code 订阅配额余量与重置时间
- 生成每周用量报告并在分享前剔除敏感细节

## 场景标签

 · 领域:开发者工具/用量与成本监控

## 证据(README 行号)

> L1: # RepoSpend — AI coding costs by Git repository
> L11: Use **Node.js 24** on macOS, Linux or Windows. The CLI supports Node.js 22.12+ with built-in SQLite. Your browser o
> L100: - Your local history stays on your computer. RepoSpend runs on localhost with no telemetry, login or cloud sync, a

## 星数曲线

```mermaid
xychart-beta
    title "mehmetdemircs/RepoSpend 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cad8685367a5` · [字段定义](../../DATASET.md)*
