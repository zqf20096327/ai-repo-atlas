# luiscleto/shepherdr

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机端监控与控制 Herdr 工作区和 AI agent 的 Web 界面**

Shepherdr 是 Herdr 的配套 Web 界面，在本地机器上运行并通过私有 HTTPS 地址供手机访问。功能包括查看 agent 状态（working/blocked/idle/done 等）、读取终端输出并发送文本或快捷键、向运行中的 agent 发送文件（shepherdr share）、双向工单（agent 请求决策或分配任务）、浏览器通知，以及基于 passkey 的免账号登录。依赖本机 Herdr 0.9.0+ 或 Herdr app，提供 Linux/macOS 预编译包、go install 与源码构建三种安装方式。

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

- 手机端直接查看 agent 状态并读取/操控终端输出
- Agent 可通过 shepherdr share/ticket 命令发送文件与发起工单
- Passkey 登录、默认仅监听 loopback，支持 Tailscale Serve 私网访问
- 为 Claude Code、Codex、Gemini 等多个 coding agent 提供快捷键与斜杠命令

## 适用场景

- 在手机上查看和回复家中机器上运行中的 coding agent
- agent 遇到阻塞时通过通知打开其终端进行干预
- 让 agent 把生成的文件（如截图）分享到手机预览下载

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Shepherdr lets you check and control your local Herdr workspaces, terminals, and agents from your phone. It runs on
> L22: - **Direct terminal control** — Read output, send text or shortcuts, and give a running agent files as local paths.
> L23: - **Agent shortcuts** — Keys and slash commands for Claude Code, Codex, Gemini, Antigravity, Grok, oh-my-pi, and op

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-27", "2026-12-30"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-01 26 → 2026-12-30 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2c8a316da902` · [字段定义](../../DATASET.md)*
