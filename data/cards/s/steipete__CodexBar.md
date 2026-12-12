# steipete/CodexBar

⭐ 23,698 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/steipete/CodexBar) · [官网](https://codex.bar) · 个人维护

**在菜单栏显示 116 家 AI 编码服务用量额度的工具**

CodexBar 是一个 macOS 菜单栏应用（另有 Linux 桌面版与 CLI），用于读取并显示各 AI 编码服务的用量额度与重置倒计时，覆盖 116 个 provider。机制上复用已有会话凭证（OAuth、device flow、API key、浏览器 cookie、本地文件），不存储密码；提供会话/周/月额度窗口倒计时、余额与花费统计、provider 状态轮询与故障徽章。macOS 14+ 可通过 Homebrew 安装；Linux 版需 Qt 6.4+ 与 glibc 2.39+，并单独安装 CLI。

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

- 覆盖 116 个 AI 编码 provider 的用量与额度显示
- 复用已有会话凭证（OAuth/API key/cookie/本地文件），不存储密码
- 每 provider 一个状态图标，或合并图标模式加 provider 切换器
- 提供 macOS 应用、Linux Qt 桌面应用与跨平台 CLI 三种形态

## 适用场景

- 查看 Codex、Claude 等编码订阅的额度余量与重置时间
- 规划长任务，避开用量窗口重置时段
- 集中追踪多家 AI 服务的余额与花费

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L13: CodexBar — every AI coding limit in your menu bar. 116 providers.
> L15: Tiny macOS 14+ menu bar app that keeps **AI coding-provider limits visible** and shows when each window resets. See
> L93: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "steipete/CodexBar 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 23091 --> 23739
    line [23145, 23163, 23171, 23185, 23198, 23213, 23226, 23239, 23261, 23280, 23302, 23340, 23361, 23382, 23423, 23455, 23489, 23530, 23563, 23591, 23605, 23611, 23629, 23665, 23685]
```

2026-11-13 23,145 → 2026-12-12 23,685（+540）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a026fb3597a6` · [字段定义](../../DATASET.md)*
