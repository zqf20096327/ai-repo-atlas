# mantou132/AgentDeck

⭐ 17 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mantou132/AgentDeck) · [官网](https://agentdeck.xianqiao.wang) · 个人维护 · 中文 README

**手机远程控制电脑上编码 Agent 的端到端加密客户端**

由手机 App 与电脑端守护进程 agentdeckd 组成：在电脑上运行 Claude Code、Codex、Cursor 等 ACP 协议 Agent，通过中继服务器转发端到端加密流量，用户在手机上启动会话、批准权限请求、回答 Agent 提问、查看文件与 Git diff，并支持推送通知、语音对话、定时任务与无人值守运行。提供 iOS/Android 应用、浏览器扩展；守护进程可用 npm/Homebrew/Scoop 安装或从源码编译，中继可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议接入 Claude Code、Codex、Cursor、GitHub Copilot 等多种 Agent
- 端到端加密架构，中继仅转发密文，支持自托管中继
- 手机端批准权限请求、查看 diff、语音对话与推送通知
- 守护进程支持开机自启、防休眠与定时无人值守任务

## 适用场景

- 离开电脑时用手机远程启动和引导编码 Agent
- Agent 需要批准或输入时在手机上收到推送并及时响应
- 在 Linux 服务器或 VM 上无头运行 Agent 并远程管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: - **One app for every agent.** Claude Code, Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Qwen Code,
> L33: - **Your code stays on your machine.** Everything is end-to-end encrypted: the relay only forwards ciphertext. You 
> L47: The phone app and your computer connect through a relay. Messages are end-to-end encrypted between the app and `age

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/AgentDeck 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 15, 16, 17, 17]
```

2026-11-29 10 → 2026-12-28 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `39750829aff4` · [字段定义](../../DATASET.md)*
