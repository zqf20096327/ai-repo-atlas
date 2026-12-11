# steipete/CodexBar

⭐ 23,665 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/steipete/CodexBar) · [官网](https://codex.bar) · 个人维护

**菜单栏显示各 AI 编码服务用量与配额重置的桌面工具**

一个 macOS 14+ 菜单栏应用（另有 Linux Qt 桌面版与 CLI），将 116 个 AI 编码服务商的用量限额、额度余额、账单花销与配额重置倒计时集中展示，并提供服务商状态轮询与故障徽标。认证复用已有的 OAuth、设备码、API key、浏览器 cookie 或本地文件会话，不存储密码。可按服务商单独显示图标或合并显示。安装途径包括 Homebrew、AUR 与 GitHub Releases 预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 100,428 位贡献者
- 涨星:近 1 天 **+30**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 汇总 116 个 AI 编码服务商的用量、余额与重置倒计时
- 复用现有会话（OAuth/API key/浏览器 cookie/本地文件），不存储密码
- 提供 macOS 菜单栏、Linux 桌面应用与 CLI 三种形态
- 支持服务商状态轮询并在图标上显示故障徽标

## 适用场景

- 同时使用多个 AI 编码订阅时在菜单栏查看各自配额余量
- 规划长时间编码任务前确认周/月窗口何时重置
- 跟踪各服务商的额度余额与月度花销

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L13: CodexBar — every AI coding limit in your menu bar. 116 providers.
> L15: Tiny macOS 14+ menu bar app that keeps **AI coding-provider limits visible** and shows when each window resets. See
> L98: - Claude — OAuth API, browser cookies, or CLI PTY fallback; session and weekly usage where available.

## 星数曲线

```mermaid
xychart-beta
    title "steipete/CodexBar 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23084 --> 23717
    line [23136, 23145, 23163, 23171, 23185, 23198, 23213, 23226, 23239, 23261, 23280, 23302, 23340, 23361, 23382, 23423, 23455, 23489, 23530, 23563, 23591, 23605, 23611, 23629, 23665, 23665]
```

2026-11-12 23,136 → 2026-12-11 23,665（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d0dbdcc78cda` · [字段定义](../../DATASET.md)*
