# compoodment/agent-group-interface

⭐ 3 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/compoodment/agent-group-interface) · [官网](https://agi.putment.com/) · 个人维护

**终端里的人与编码 agent 群聊界面**

在终端中为用户与其多个编码 agent 提供共享群聊：本地保存聊天记录，每个 agent 通过各自客户端读写。支持 /add 发现已安装的 agent 程序、@name 定向发送、/leave /join /who 管理、任务侧栏。提供每日 dev 预览通道、版本更新与聊天 ZIP 备份/恢复。仅支持 Linux（Python 3.11+、UTF-8 终端），当前为 0.2.0-alpha.1，MIT 许可，图像剪贴板依赖 libX11 与 GTK 3 绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在单一终端会话中同时连接 Claude Code、Codex、Gemini、OpenCode 等多个 agent
- 聊天记录本地存储，支持 ZIP 备份与恢复到新文件夹
- @name 定向请求、/leave /join /who 等 agent 会话管理命令
- 通过 SSH 连接其他计算机上的 agent

## 适用场景

- 让一个 agent 改代码、另一个 agent 在同一会话里审查
- 在同一终端跟进多个并行任务的回复与待办
- 本地保存并备份与 agent 的协作聊天记录

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A group chat for you and your agents.** Give your coding agents a shared
> L9: your machine. Each connected agent reads it through its own client.
> L44: Run `agi`. A new chat starts empty. Type `/add` to see which agent programs are

## 星数曲线

```mermaid
xychart-beta
    title "compoodment/agent-group-interface 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d16429ce265e` · [字段定义](../../DATASET.md)*
