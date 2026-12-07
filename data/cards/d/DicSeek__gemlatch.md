# DicSeek/gemlatch

⭐ 74 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端变成本地编码代理与宿主代理的省额子代理**

单个 Rust 二进制实现的本地 MCP 网关，提供两种模式：默认安全模式通过官方 Custom MCP Apps/Developer Mode 将 Gemini Web 接入本地仓库，暴露 8 个锁定在 --root 内的沙箱工具（快照、检索、补丁、回滚等）；可选 delegate 模式通过仅回环的 Chrome CDP 编排器，让 Claude Code、Cursor、Antigravity 将多文件任务委派给 Gemini Web，等待期间不消耗宿主 token，返回不超过 3 KiB 的 JSON 报告。依赖 Google 官方 Developer Mode 的四项账号条件与公网 HTTPS 隧道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯官方 Streamable HTTP MCP，零浏览器自动化，8 个沙箱工具加原子快照与回滚
- delegate 模式下宿主代理等待期间消耗 0 token，接收 ≤3 KiB JSON 报告
- 单 Rust 二进制，支持 ngrok/cloudflared 隧道与 43 字符密钥鉴权
- install-rule 命令为 Antigravity/Claude Code/Cursor 写入自动委派规则

## 适用场景

- 让 Claude Code/Cursor 把重型仓库侦察与编辑任务委派给 Gemini Web
- 直接在 Gemini Web 聊天中对本地仓库执行带回滚的安全补丁
- 在不消耗宿主模型配额的情况下运行多文件子代理任务

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to Gemini Web while spending `0` host tokens waitin
> L55: Zero browser automation — pure official Streamable HTTP MCP. Exposes **8 sandboxed tools** locked to `--root` (`wor
> L58: Adds `get_pending_task` and `report_task_done` plus a loopback-only Chrome CDP orchestrator so Claude Code, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7 --> 80
    line [13, 26, 42, 49, 59, 74]
```

2026-12-02 13 → 2026-12-07 74（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2c982a6a5389` · [字段定义](../../DATASET.md)*
