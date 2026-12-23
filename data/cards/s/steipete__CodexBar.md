# steipete/CodexBar

⭐ 23,878 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/CodexBar) · [官网](https://codex.bar) · 个人维护

**菜单栏显示各 AI 编程服务商用量与限额的监控工具**

macOS 14+ 菜单栏应用（另有 Linux 桌面版与 CLI），读取用户已有的服务商会话（OAuth、设备流、API key、浏览器 Cookie、本地文件）获取各 AI 编程服务的用量窗口、重置倒计时、余额与花费，不存储密码。支持每个服务商一个状态图标或合并图标模式，轮询服务商状态页显示故障徽章。MIT 许可，macOS 经 Homebrew 或 GitHub Releases 安装，Linux 依赖 Qt 6 与单独安装的 CLI。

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

- 覆盖 119 个 AI 编程服务商的用量与重置倒计时
- 复用已有会话（OAuth/API key/Cookie/本地文件），不存密码
- 提供 macOS 菜单栏应用、Linux Qt 桌面应用与 CLI 三种形态
- 服务商状态轮询与故障徽章显示

## 适用场景

- 在菜单栏查看各 AI 编程订阅的用量余量与重置时间
- 规划长任务以避开每周/每月限额窗口
- 集中追踪各服务商的余额与花费

## 场景标签

 · 领域:开发者工具/AI 服务用量监控

## 证据(README 行号)

> L15: Tiny macOS 14+ menu bar app that keeps **AI coding-provider limits visible** and shows when each window resets. See
> L93: ## Providers
> L98: - Claude — OAuth API, browser cookies, or CLI PTY fallback; session and weekly usage where available.

## 星数曲线

```mermaid
xychart-beta
    title "steipete/CodexBar 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23221 --> 23937
    line [23280, 23302, 23340, 23361, 23382, 23423, 23455, 23489, 23530, 23563, 23591, 23605, 23611, 23629, 23665, 23685, 23698, 23716, 23730, 23749, 23767, 23796, 23814, 23837, 23852, 23860, 23878]
```

2026-11-24 23,280 → 2026-12-23 23,878（+598）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bb1b807a2936` · [字段定义](../../DATASET.md)*
