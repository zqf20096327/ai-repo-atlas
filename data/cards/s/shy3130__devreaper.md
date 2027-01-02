# shy3130/devreaper

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/shy3130/devreaper) · 个人维护 · 中文 README

**给开发者和 AI Agent 用的本地磁盘清理与归档工具**

面向开发者与其 AI 编码 Agent 的本地磁盘与环境管理工具，以单个 Rust 二进制分发，覆盖 macOS/Linux/Windows。核心机制：清理前先归档小型产出（默认≤5 MiB/文件），把构建目录与临时文件移入同卷可逆隔离区（默认 24h 保留），移动前做 5 层实时安全检查（OS 路径/符号链接/活动进程/打开文件/定时任务）。通过 `devreaper setup` 为 9 种 AI Agent/Harness 安装 Skill、MCP 服务器（10 工具）与 hooks；TUI 与内置 Web 控制台可在无 AI 时独立使用。AGPL-3.0 与商业双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 Codex、Claude Code、Cursor 等 9 种 AI Agent 一键安装 Skill/MCP/hooks
- 清理前归档小型产出，临时文件进可逆隔离区（可配置 TTL）
- 5 层实时安全检查，移动前复查进程/打开文件/定时任务
- 单个 Rust 离线二进制覆盖 12+ 开发栈，零遥测

## 适用场景

- AI Agent 长时间运行任务后自动清理产生的临时文件与虚拟环境
- 清理前先把实验报告、指标等小产出归档以便后续检索复用
- 多 Agent 共用构建目录时去重统计各 Agent 的磁盘占用
- 不用 AI 时通过 TUI 或 Web 控制台手动审查并清理磁盘

## 场景标签

 · 领域:开发者工具/磁盘管理

## 证据(README 行号)

> L9:  AI Agents and Harnesses (MCP, Hooks, Skill)
> L25: **DevReaper equips AI agents with a built-in Skill, MCP tools, and session hooks to guard your disk automatically**
> L42: - **Use it right inside chat, and reuse archived findings**: Ask your agent to audit disk space, run data analysis 

## 星数曲线

```mermaid
xychart-beta
    title "shy3130/devreaper 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 4 --> 16
    line [5, 11, 14, 15, 15]
```

2026-12-23 5 → 2027-01-02 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dba1cfb1535f` · [字段定义](../../DATASET.md)*
