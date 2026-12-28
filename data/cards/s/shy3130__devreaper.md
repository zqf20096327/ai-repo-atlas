# shy3130/devreaper

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/shy3130/devreaper) · 个人维护 · 中文 README

**为开发者和 AI Agent 提供的本地磁盘清理与归档工具**

面向运行长任务（编码、量化、数据挖掘、大型重构）的开发环境，识别 12+ 开发栈的虚拟环境、构建目录与临时文件，先将小体积产出验证归档，再把大体积临时文件移入可恢复隔离区，移动前做进程锁、打开文件与计划任务等 5 层安全检查。通过 Skill、MCP 工具（10 个工具 + 4 个提示词）与 hooks 接入 Codex、Claude Code、Cursor 等 9 种 agent 客户端；无 AI 时可独立运行 TUI 与本地 Web 控制台。单个 Rust 二进制，AGPL-3.0 与商业双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- devreaper setup 一条命令为 9 种 AI agent 客户端安装 Skill、MCP 与 hooks，修改前自动备份配置
- 5 层安全检查：OS 路径与符号链接拦截、活动进程/打开文件/计划任务复查、60 秒内新写入目录跳过
- 小产出先归档（默认 ≤5 MiB/文件，后续对话可检索），大体积临时文件进可配置 TTL 的同卷隔离区
- MCP 清理需人工 confirm_token，永久清除仅限 UI 操作

## 适用场景

- AI agent 跑长任务前后自动检查可复用环境、归档结果并清理临时文件
- 在同一台机器上追踪 Claude Code 与 Codex 各自的磁盘占用与共享目录
- 不通过 AI，直接用 TUI 或本地 Web 控制台预览并恢复性清理构建产物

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
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 16
    line [5, 11, 14, 15, 15]
```

2026-12-23 5 → 2026-12-28 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bc1b4bb74509` · [字段定义](../../DATASET.md)*
