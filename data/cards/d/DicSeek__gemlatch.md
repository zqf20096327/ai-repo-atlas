# DicSeek/gemlatch

⭐ 455 · Rust · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端变成本地 Coding Agent 与零令牌等待子代理**

单一 Rust 二进制实现的本地网关：通过 Google 官方 Custom MCP Apps / Gemini Developer Mode（Streamable HTTP），让 Gemini Web 以 8-12 个沙箱化工具读写本地仓库，或在 Claude Code、Cursor、Antigravity 中作为子代理承接任务，宿主代理等待期间不消耗令牌。依赖个人 Google 账号、英文界面及公网 HTTPS 隧道（ngrok/cloudflared）。提供文件写入围栏、密钥脱敏、git 快照回滚、worktree 隔离与最多 8 并发的 DAG 批量调度。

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

- 通过官方 MCP Developer Mode 接入 Gemini Web，零浏览器自动化的默认模式
- safe_patch 写入围栏、敏感文件脱敏、原子快照回滚
- delegate 模式经 Chrome CDP 实现宿主代理自动委派与 JSON 报告返回
- Swarm 模式支持最多 8 并发 worker 与 depends_on DAG 批量调度

## 适用场景

- 让 Gemini Web 直接检视和修改本地仓库代码
- 把大型仓库任务委派给子代理，宿主不耗令牌等待
- 多任务并行跑代码审查/侦察类批处理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to **up to 8 concurrent Gemini Web subagents (Swarm
> L24: Google also requires a **public HTTPS Streamable HTTP** endpoint (MCP `2025-03-26`–`2025-11-25`) — direct `localhos
> L58: Chat with Gemini Web about your local repo over official Streamable HTTP MCP with zero browser automation. The defa

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 451
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400, 412]
```

2026-12-02 13 → 2026-12-17 412（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0fed46ef3aff` · [字段定义](../../DATASET.md)*
