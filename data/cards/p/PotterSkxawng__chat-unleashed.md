# PotterSkxawng/chat-unleashed

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/PotterSkxawng/chat-unleashed) · 个人维护

**让 ChatGPT 经 MCP 隧道操作本地 Apple Silicon Mac 的开源服务器**

一个运行在本地 Mac 上的 MCP 服务器，通过 OpenAI Secure MCP Tunnel 的出站连接让 ChatGPT 调用本地工具：执行 Shell 命令、读写文件、屏幕捕获与键盘鼠标控制、Chromium/Safari 浏览器自动化、iWork 文档编辑以及日历等 macOS 应用操作，共暴露 90 个 MCP 工具。附 CLI 负责 setup/connect/doctor/update，支持不中断隧道的分阶段更新。服务器仅绑定回环地址，不具备沙箱，run_command 拥有当前 macOS 账户的全部权限。要求 Apple Silicon、Node.js 20.11.1+ 与 ChatGPT 工作区的 Secure MCP Tunnels 访问权限，目前未发布到 npm，需从 GitHub 检出安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 暴露 90 个 MCP 工具，覆盖终端、computer use、浏览器与 iWork
- 经出站 OpenAI Secure MCP Tunnel 连接，本地服务器仅绑定 loopback
- 隧道不中断的分阶段更新（SHA-256 校验、隔离预检、自动回滚）
- audit log 对疑似密钥字段与含内容参数做脱敏

## 适用场景

- 让 ChatGPT 在对话中直接操作我 Mac 上的文件、终端和应用
- 用 ChatGPT 自动化浏览器操作或编辑 iWork 文档
- 在正常 Chat 额度内执行本地 agentic 工作而不消耗 Work/Codex 配额

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Give ChatGPT local access to your Apple Silicon Mac through MCP.**
> L11: Chat Unleashed is an open-source MCP server that lets ChatGPT run commands, work with files, inspect the screen, co
> L15: Chat is where most work starts, but normal Chat does not natively act on your Mac. Work and Codex can carry out age

## 星数曲线

```mermaid
xychart-beta
    title "PotterSkxawng/chat-unleashed 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d89d8f3a4559` · [字段定义](../../DATASET.md)*
