# EXXETA/exxperts

⭐ 518 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/EXXETA/exxperts) · [官网](https://exxperts.ai) · 组织维护

**按项目分房间的桌面 AI 工作台：记忆透明可撤销**

一款免费开源的 Electron 桌面应用，为每个项目提供独立"房间"，各含自己的笔记文件、指令、文件夹与 AI 模型。核心机制是透明学习：回答数分钟后把要点存为笔记，每次保存都在聊天中显示、可在 History 中撤销，记忆以 Markdown 文件存于 ~/.exxperts 供任意编辑器打开。支持文件阅读（Word/PDF/Excel/PowerPoint）、定时任务、Skills、MCP 与连接器，权限分 Always allow/Ask first/Blocked 三级。使用需自备 ChatGPT Plus/Pro、Claude Pro/Max、GitHub Copilot 订阅或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆保存前可见、可在 History 中撤销，记忆为本地 Markdown 文件
- 每房间独立笔记、指令、文件夹与模型，可中途切换模型保留记忆
- 支持订阅登录（ChatGPT Plus/Pro、Claude Pro/Max、GitHub Copilot）与多家 API key
- 支持 MCP 服务器、连接器权限分级（Always allow/Ask first/Blocked）与定时任务

## 适用场景

- 为每个项目建独立 AI 助手房间，保留各自的长期记忆
- 希望审查并撤销 AI 自动记住的内容
- 用现有 ChatGPT/Claude/Copilot 订阅做日常工作
- 定时自动起草周报等周期性任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8:  Mac (Apple silicon) · Windows (64-bit) · Linux and Intel Mac Free and open source · No account with us · ChatGPT Pl
> L41: A room's memory lives in one file, `~/.exxperts/app/personalized-agents/<room>/L1b/current.md`, and any editor can 
> L57: **Sign in** with ChatGPT Plus or Pro, Claude Pro or Max, or GitHub Copilot. A free ChatGPT account, a Gemini subscr

## 星数曲线

```mermaid
xychart-beta
    title "EXXETA/exxperts 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 460 --> 523
    line [465, 466, 467, 468, 511, 516, 517, 518, 518]
```

2026-11-17 465 → 2026-12-16 518（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `ad2a88b0e867` · [字段定义](../../DATASET.md)*
