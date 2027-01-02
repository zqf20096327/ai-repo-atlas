# anolilab/neore

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/anolilab/neore) · 组织维护

**面向个人用户的多模型聊天与本地代理审批应用**

一个可部署在 Cloudflare Workers 上的聊天应用，支持 Web、桌面（Electron）、手机、浏览器扩展、消息平台（Telegram/Slack/Discord）、终端与公共 API 多端使用。用户可为每个会话选择 12 家厂商的模型并自带 API key；桌面端代理可读取共享文件夹、执行 shell 命令、调用 MCP 服务器，执行前需在本地窗口逐项审批，并支持手机端 Approve/Deny 推送。还提供定时/webhook 触发的自主运行、worktree 隔离、检查点恢复、知识库检索、内存与共享协作。从源码运行需 Node.js、pnpm 12 与 Rust 工具链，许可为 FSL-1.1-ALv2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 12 家模型厂商，用户可添加自己的 API key
- 本地代理执行 shell/MCP 前需审批，网页与服务器无法代答
- 定时、webhook、网页变化等触发器驱动的自主代理会话
- 聊天级 worktree 隔离、检查点回滚与跨设备续聊

## 适用场景

- 在统一界面管理多个厂商模型的日常对话
- 让代理在本机文件夹中执行编码任务并逐条审批命令
- 通过手机推送远程批准或拒绝代理的操作
- 上传 PDF/DOCX 等文件作为回答时的检索知识库

## 场景标签

`聊天机器人` `AI 助手` `编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5: A chat app for many AI models, with agents that can work on your own computer and ask before they act.
> L34: Choose a model when you start a chat, and a different one for the next. Twelve makers are in the list, and you can 
> L41: With the desktop app, the assistant can use the folders you share, run shell commands and call MCP servers on

## 星数曲线

```mermaid
xychart-beta
    title "anolilab/neore 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b41d84e86c8a` · [字段定义](../../DATASET.md)*
