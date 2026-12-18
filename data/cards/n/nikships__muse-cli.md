# nikships/muse-cli

⭐ 240 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/nikships/muse-cli) · [官网](https://muse-cli-web.web.app) · 个人维护

**在终端与 muse.ai 个人 AI 代理对话的命令行客户端**

muse.ai 个人 AI 代理的命令行客户端：在终端进行聊天、边聊、feed、goals、ideas 与会话管理，无需浏览器。通过 HTTPS 认证加 Noise-XX 加密 WebSocket 连接用户的个人 VM。安装器自动补齐 uv、Python 3.10+、PyPI 包与 Bun；登录通过导出浏览器 cookie（Firefox 直接读取，macOS Chromium 经钥匙串，Linux/Windows Chrome 经 agent-browser 调试端口）。全屏界面基于 OpenTUI，需 Bun 1.3.14+；所有命令输出 JSON 可供脚本与 AI 代理调用，并自带 agent skill 供编码代理驱动。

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

- 全屏终端应用（OpenTUI/Bun）覆盖 chat、feed、goals、ideas、tasks、mail、files
- 所有命令输出 JSON，可接入 jq、cron 与其他 AI 代理
- 自带 agent skill，编码代理可代为执行只读命令
- 支持 457 个网关方法的 raw 命令透传

## 适用场景

- 在终端直接与 muse.ai 代理聊天而不开浏览器
- 用脚本和 cron 自动化调用 muse.ai 代理
- 让编码代理通过 skill 驱动 muse-cli 完成查询

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L75: A command-line client for your personal muse.ai AI agent: chat from the terminal, automate it with scripts, and man
> L77: - **A full-screen app:** `muse-cli` opens a chat app built on OpenTUI, with your chats, feed, goals, ideas, tasks, 
> L79: - **Script it:** every command prints JSON, so it pipes into `jq`, cron jobs, and other AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "nikships/muse-cli 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 106 --> 252
    line [118, 119, 122, 123, 124, 127, 128, 130, 133, 136, 138, 140, 141, 143, 157, 168, 185, 197, 214, 224, 228, 240]
```

2026-11-19 118 → 2026-12-18 240（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `14cdf504a8f4` · [字段定义](../../DATASET.md)*
