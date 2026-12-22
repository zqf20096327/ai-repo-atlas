# mnkz/pocket-super-agent-station

⭐ 3 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mnkz/pocket-super-agent-station) · [官网](https://mnkz.github.io/pocket-super-agent-station/) · 个人维护

**桌面编排站：隔离运行多个编码 agent CLI 并计量配额成本**

基于 Tauri 2 + Rust 核心 + React 的 Windows 桌面应用，用于编排 Claude Code、Codex、Antigravity (agy) 与 Grok CLI：每个 agent 在独立 git worktree 中运行，项目级 station 隔离缓存、临时目录与端口。内置本地 MCP 服务器实现 orchestrator 委派、CLI 间交叉评审、best-of-N 与任务图；读取 Claude Code 与 Codex 本地日志，以套餐配额百分比展示成本；默认启用最小上下文、按任务级别选择模型与 effort。仅支持 Windows，需 PATH 中已装至少一个 agent CLI 与 Git。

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

- 每个 agent 独立 git worktree 与 station（缓存/临时目录/端口隔离）
- 本地 MCP 服务器编排多 CLI：spawn_agent 等工具与 chat 线程
- 按任务级别路由模型与 effort，最小上下文降低 token 消耗
- 成本以真实套餐配额百分比展示，附内置基准测试套件

## 适用场景

- 同时并行运行多个编码 agent 且互不冲突
- 按套餐配额监控每个任务/项目/agent 的 token 消耗
- 让 orchestrator 在多个 CLI 间委派并交叉评审代码任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: A light desktop app (Tauri 2, Rust core, React UI), native on Windows. It drives Claude Code, Codex, Antigravity (`
> L36: - **One orchestrator, several CLIs.** An orchestrator agent delegates work to Claude Code, Codex, Antigravity and G
> L49: |CLI detection|Finds `claude`, `codex`, `agy` (Antigravity) and `grok` on the PATH, with version and login status. 

## 星数曲线

```mermaid
xychart-beta
    title "mnkz/pocket-super-agent-station 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `bba5fe15d3c9` · [字段定义](../../DATASET.md)*
