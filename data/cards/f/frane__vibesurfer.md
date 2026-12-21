# frane/vibesurfer

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/frane/vibesurfer) · [官网](https://crates.io/crates/vibesurfer) · 个人维护

**为 LLM agent 设计的浏览器守护进程与 CLI**

用 Rust 编写的原生浏览器守护进程，macOS/Linux/Windows 分别基于 WKWebView/WebKitGTK/WebView2 系统引擎运行，无需下载 Chromium。面向 agent 场景优化：页面读取返回紧凑的无障碍树与状态 token，写入前校验 token 避免过期点击，输入为原生 OS 事件。提供请求拦截、录制、passkeys 等浏览器测试能力，通过 SKILL.md/MCP server 接入 Claude Code、Cursor 等客户端，全部调用写入本地 SQLite 日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于系统原生 WebView 引擎（WKWebView/WebKitGTK/WebView2），无需 Chromium 下载
- 紧凑 accessibility tree 与增量读取，返回状态 token 校验防过期点击
- 原生 OS 输入事件（isTrusted=true），支持请求拦截/录制/passkeys
- 一条命令为 Claude Code、Claude Desktop、Cursor、Codex 等安装 skill/MCP server

## 适用场景

- 让 Claude Code 等 agent 自动浏览网页并操作页面
- 在现有 Playwright 测试套件上以更小安装体积运行测试
- 需要审计 agent 每次浏览器调用的场景

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A browser for LLMs, not humans.
> L17: vibesurfer is a native browser daemon in Rust on the real system engine: WKWebView on macOS, WebKitGTK on Linux, We
> L42: This finds Claude Code, Claude Desktop, Cursor, Codex, Antigravity and OpenClaw and gives each the skill file, the 

## 星数曲线

```mermaid
xychart-beta
    title "frane/vibesurfer 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `edf55bd76d26` · [字段定义](../../DATASET.md)*
