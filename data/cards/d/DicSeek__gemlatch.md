# DicSeek/gemlatch

⭐ 475 · Rust · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端接入 MCP 的本地编码代理网关与子代理调度器**

单个 Rust 二进制实现的网关：通过 Google 官方 Custom MCP Apps（Developer Mode）让 Gemini Web 读写、修补并测试本地项目，提供沙盒化工具（safe_patch、scoped_exec、rollback_last）与密钥脱敏、写围栏、乐观并发检查。可选 delegate 模式经 Chrome CDP 让 Claude Code、Cursor、Codex、Antigravity 把任务委派给最多 8 个并发 Gemini Web worker，支持 DAG 批量调度与 git worktree 隔离。依赖个人 Google 账号、英文界面及公网 HTTPS 隧道（ngrok/cloudflared）。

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

- 经 Google 官方 MCP Developer Mode 接入 Gemini Web，零浏览器自动化（默认模式）
- 沙盒工具：写围栏、敏感文件脱敏、expected_sha256 乐观并发、原子回滚
- delegate 模式下主机代理可委派任务给最多 8 个并发 Gemini Web worker
- DAG 批量调度、git worktree 隔离与 --detach 等待期间不消耗主机 token

## 适用场景

- 用 Gemini 网页端免费额度对本地仓库做读取、修改与测试
- 在 Claude Code/Cursor 中把部分任务自动委派给 Gemini Web 子代理
- 多任务并行编码时用 worktree 隔离避免相互干扰

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Use Gemini Web to read, edit and test a local project through MCP. Claude Code, Cursor, Codex and Antigravity can al
> L32: Google also requires a **public HTTPS Streamable HTTP** endpoint (MCP `2025-03-26`–`2025-11-25`) — direct `localhos

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 513
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400, 412, 455, 468]
```

2026-12-02 13 → 2026-12-19 468（+455）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c1433e29c69` · [字段定义](../../DATASET.md)*
