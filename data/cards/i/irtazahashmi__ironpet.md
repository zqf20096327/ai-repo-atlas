# irtazahashmi/ironpet

⭐ 16 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/irtazahashmi/ironpet) · [官网](https://ironpet.ai) · 个人维护

**在 Mac/iPhone/Watch 上监控并批准编程 agent 的桌面伴侣应用**

ironpet 是一款开源桌面宠物形态的 agent 管理伴侣：通过 hooks 接收 Claude Code、Cursor、Codex、Gemini CLI 等编程 agent 的会话状态，以 ACP 协议实现 Allow/Deny 审批推送，可在 Mac、iPhone 与 Apple Watch 上响应。本地语音模型支持语音交互与唤醒词，另有本地会议记录（说话人分离）、Memory 页面、日志与周报、PR/CI/Sentry 告警自动化。数据保存在本机，无自有云与账户；语音、屏幕、控制等功能默认关闭，需手动开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hooks 与 ACP 协议查看 agent 会话并进行 Allow/Deny 审批
- iPhone/Apple Watch 经 Wi-Fi 或 Tailscale 配对远程审批与语音对话
- 本地语音模型、端上说话人分离的会议记录、Memory 与日记
- MIT 许可，聊天经用户已有 agent 登录，应用自身不持有 API key

## 适用场景

- 离开电脑时在手机或手表上批准 agent 的编辑与命令
- 集中查看多个编程 agent 会话的运行状态与待办审批
- 在本地记录会议并维护项目与人员记忆笔记

## 场景标签

`语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L17: Free, open-source companion for Claude Code, Cursor, Codex, and Gemini CLI. Ghost, a chibi direwolf floating beside
> L64: ironpet needs macOS 14 or later, and an agent: one you already have signed in, such as Claude Code, Cursor, Codex o
> L79:     App -- "ACP over stdio" --> Agent[cursor-agent acp / gemini --acp / adapter + your claude]

## 星数曲线

```mermaid
xychart-beta
    title "irtazahashmi/ironpet 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-21 15 → 2026-12-26 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9f20240f3108` · [字段定义](../../DATASET.md)*
