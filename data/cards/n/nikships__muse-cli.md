# nikships/muse-cli

⭐ 298 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nikships/muse-cli) · [官网](https://muse-cli-web.web.app) · 个人维护 · 中文 README

**在终端访问个人 muse.ai AI agent 的 CLI 客户端**

muse-cli 是 muse.ai 个人 AI agent 的命令行客户端：支持全屏聊天界面（基于 OpenTUI，需 Bun）、逐行聊天、以 JSON 输出所有命令结果以便接入 jq 与脚本，覆盖 side chats、feed、goals、ideas、sessions 等功能，并提供 raw 命令访问全部 457 个网关方法。登录通过读取浏览器中 muse.ai 的 cookies（支持 Firefox、Chrome 系及手工导入），随后经 HTTPS 认证与 Noise-XX 加密 WebSocket 连接个人 VM，无需打开浏览器。附带 agent skill 供编码 agent 驱动。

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

- 所有命令输出 JSON，可管道进 jq、cron 与其他 AI agent
- 通过加密 Noise-XX WebSocket 直连个人 VM 的网关协议
- 从 Firefox/Chrome/Arc/Edge 等浏览器读取 muse.ai 登录 cookies 完成认证
- 内置 agent skill，编码 agent 可代为执行只读命令

## 适用场景

- 在终端直接与个人 muse.ai agent 聊天而无需浏览器
- 用脚本和 cron 定时自动化操作 agent 的 goals/feed/sessions
- 让编码 agent 通过 skill 驱动 muse.ai agent 执行任务

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L75: A command-line client for your personal muse.ai AI agent: chat from the terminal, automate it with scripts, and man
> L79: - **Script it:** every command prints JSON, so it pipes into `jq`, cron jobs, and other AI agents.
> L81: - **Agent-ready:** ships an agent skill so coding agents can drive your muse.ai agent for you.

## 星数曲线

```mermaid
xychart-beta
    title "nikships/muse-cli 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 309
    line [136, 138, 140, 141, 143, 157, 168, 185, 197, 214, 224, 228, 240, 245, 249, 250, 252, 254, 262, 265, 270, 273, 277, 288, 294, 294]
```

2026-12-03 136 → 2027-01-02 294（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `bc0dac9caa29` · [字段定义](../../DATASET.md)*
