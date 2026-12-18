# DicSeek/gemlatch

⭐ 455 · Rust · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端变成本地 Coding Agent 与零等待子代理的 Rust 网关**

单二进制 Rust 网关，通过 Google 官方 Gemini Apps Developer Mode（Custom MCP / Streamable HTTP）把 Gemini 网页端接入本地仓库工作流。默认模式暴露 8 个沙箱化工具（safe_patch、scoped_exec、rollback_last 等），配合写围栏、SHA 并发校验与密钥脱敏；delegate 模式经 Chrome CDP 让 Claude Code/Cursor/Antigravity 把任务委派给 Gemini Web，支持最多 8 并发 worker、DAG 批量调度与 git worktree 隔离。依赖公共 HTTPS 隧道（ngrok/cloudflared）与个人 Google 账号，Workspace 账号不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 MCP Developer Mode 接入 Gemini Web，零浏览器自动化默认模式
- 沙箱化工具集：safe_patch 写围栏、scoped_exec 命令白名单、rollback_last 快照回滚
- Swarm 模式最多 8 并发 worker，支持 DAG 依赖调度与 worktree 写隔离
- install-rule 写入 Claude Code/Cursor/Antigravity 规则或 SKILL.md 实现自动/按需委派

## 适用场景

- 让 Claude Code 或 Cursor 把繁重仓库工作委派给 Gemini Web，等待期间不消耗 host token
- 直接在 Gemini 网页端对话中检查、修改本地代码仓库
- 批量并行跑多任务代理工作流，用 git worktree 隔离写入

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to **up to 8 concurrent Gemini Web subagents (Swarm
> L24: Google also requires a **public HTTPS Streamable HTTP** endpoint (MCP `2025-03-26`–`2025-11-25`) — direct `localhos

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 499
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400, 412, 455]
```

2026-12-02 13 → 2026-12-18 455（+442）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `10906b377005` · [字段定义](../../DATASET.md)*
