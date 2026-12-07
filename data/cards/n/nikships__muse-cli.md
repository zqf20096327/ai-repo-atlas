# nikships/muse-cli

⭐ 141 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nikships/muse-cli) · [官网](https://muse-cli-web.web.app) · 个人维护

**在终端访问个人 muse.ai agent 的命令行客户端**

muse-cli 是个人 muse.ai AI agent 的命令行客户端：直接对接该服务的网关协议（HTTPS 认证后经 Noise-XX 加密 WebSocket 连接个人 VM），支持终端聊天、侧聊、feed、goals、ideas、sessions 等管理，无需浏览器。所有命令输出 JSON，可管道给 jq、cron 或其他 agent；全屏界面基于 OpenTUI，需 Bun 1.3.14+。登录通过读取浏览器 cookie（Firefox/macOS Chromium 或经 agent-browser、手动复制）完成，文件权限设为 600。面向使用 muse.ai 并偏好终端工作流的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接实现 muse.ai 网关协议：HTTPS 认证 + Noise-XX 加密 WebSocket
- 所有命令输出 JSON，可脚本化并与其他 AI agent 管道组合
- raw 子命令可调用全部 457 个网关方法
- 全屏 TUI（OpenTUI）与普通逐行聊天两种界面，支持 --demo 模式

## 适用场景

- 不打开浏览器在终端与个人 muse.ai agent 对话
- 用脚本或 cron 自动化调用 agent 功能
- 让编码 agent 通过内置 skill 代为操作 muse.ai agent
- 无障碍场景下用逐行纯文本聊天配合屏幕阅读器

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: A command-line client for your personal muse.ai AI agent: chat from the terminal, automate it with scripts, and man
> L20: - **Script it:** every command prints JSON, so it pipes into `jq`, cron jobs, and other AI agents.
> L21: - **Full coverage:** named commands for the common tasks, plus a `raw` escape hatch for all 457 gateway methods.

## 星数曲线

```mermaid
xychart-beta
    title "nikships/muse-cli 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 49 --> 149
    line [57, 100, 102, 103, 107, 113, 115, 118, 119, 122, 123, 124, 127, 128, 130, 133, 136, 138, 140, 141]
```

2026-11-07 57 → 2026-12-07 141（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0199ded12ea7` · [字段定义](../../DATASET.md)*
