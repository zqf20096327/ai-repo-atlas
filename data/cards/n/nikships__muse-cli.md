# nikships/muse-cli

⭐ 228 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nikships/muse-cli) · [官网](https://muse-cli-web.web.app) · 个人维护

**在终端使用个人 muse.ai AI 代理的命令行客户端**

muse-cli 是连接个人 muse.ai AI 代理的 CLI 客户端：在终端聊天，管理侧聊、feed、目标、想法、任务、邮件与文件，无需浏览器。通过 HTTPS 认证后经 Noise-XX 加密 WebSocket 直连个人 VM 的网关协议。提供基于 OpenTUI 的全屏应用（需 Bun）与纯文本聊天两种模式；所有命令输出 JSON，可管道至 jq、cron 与其它 AI 代理，并附带 agent skill 供编码代理驱动。登录通过导出浏览器 cookie 实现（Firefox 直接读取，macOS Chromium 读钥匙串，Linux/Windows Chrome 走 agent-browser 远程调试，Safari 手动复制）。部分功能按账户灰度开放。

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

- 全命令输出 JSON，可脚本化并供其它 AI 代理调用
- raw 命令覆盖全部 457 个网关方法
- 内置 agent skill，编码代理可代为执行只读操作
- 浏览器 cookie 一键导出登录，token 复用 15 分钟

## 适用场景

- 不开浏览器在终端与 muse.ai 代理聊天
- 用脚本和 cron 自动化代理任务
- 让编码代理代为查询代理状态与目标

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: A command-line client for your personal muse.ai AI agent: chat from the terminal, automate it with scripts, and man
> L22: - **Script it:** every command prints JSON, so it pipes into `jq`, cron jobs, and other AI agents.
> L23: - **Full coverage:** named commands for the common tasks, plus a `raw` escape hatch for all 457 gateway methods.

## 星数曲线

```mermaid
xychart-beta
    title "nikships/muse-cli 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 105 --> 234
    line [115, 118, 119, 122, 123, 124, 127, 128, 130, 133, 136, 138, 140, 141, 143, 157, 168, 185, 197, 214, 224]
```

2026-11-17 115 → 2026-12-16 224（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ee1b1745aad8` · [字段定义](../../DATASET.md)*
