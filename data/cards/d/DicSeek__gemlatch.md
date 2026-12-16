# DicSeek/gemlatch

⭐ 400 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini Web 变成本地编码代理或零等待子代理的 MCP 网关**

单二进制 Rust 网关，通过 Google 官方 Gemini Developer Mode 的 Streamable HTTP MCP 将 Gemini Web 接入本地仓库工作。两种模式：默认模式暴露 8 个沙箱工具（safe_patch、scoped_exec、rollback_last 等）直接以 Gemini Web 作为本地编码代理；delegate 模式经 Chrome CDP 让 Claude Code、Cursor、Antigravity 派发任务并返回 JSON 报告，等待期间不消耗宿主 token。要求个人 Google 账号、英文界面、公网 HTTPS 隧道（ngrok/cloudflared）。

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

- 单 Rust 二进制 MCP 网关，基于官方 Custom MCP Apps Developer Mode
- 默认 8 个沙箱工具：safe_patch 写围栏、allowlist 命令、快照回滚
- delegate 模式经 Chrome CDP 支持宿主代理自动派发任务
- 协议级密钥脱敏、乐观并发 CAS、git worktree 隔离与补丁导出

## 适用场景

- 用 Gemini Web 额度直接对本地仓库做编码代理任务
- 让 Claude Code / Cursor 把耗时仓库工作派发给 Gemini 并零 token 等待
- 在受限写围栏与密钥脱敏保护下让模型修改代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to Gemini Web while spending `0` host tokens waitin
> L90: |GemLatch|Single-binary MCP gateway for local coding and multimodal Gemini Web delegation.|

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 438
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400]
```

2026-12-02 13 → 2026-12-16 400（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `4f5a3bfb5923` · [字段定义](../../DATASET.md)*
