# utazora/utazora

⭐ 254 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/utazora/utazora) · [官网](https://utazora.com) · 组织维护 · 中文 README

**把 Claude/Codex/Gemini/Cursor 等拉进同一聊天室的本地多 Agent 协作工具**

本地运行的聊天室应用：自动发现并连接电脑上已有的 AI 编码应用（Claude Code、Codex、Gemini CLI、Cursor 等，宣称支持 36 个），用 @名字 的方式点名提问，多个 AI 可互读对话并相互检查。提供 diff/PR 审批、worktree、终端、浏览器预览、语音对话、手机提醒、Slack/GitHub 远程调用，并实现 MCP（多版本）与 A2A 协议。无需账号，历史存于本地 SQLite；云端模型仍按各家账户计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @点名让多个 AI 同室回答与互相审查，支持 @all 群发与盲评对比
- 支持 MCP（2026-07-28 至 2025-03-26 多版本）与 A2A v1.0 协议
- 可接入本地模型（Ollama/LM Studio）或自带 API key 的房间内 AI
- 提供 81 个 MCP 工具：审批/文件租约、worktree、浏览器与 Computer Use、记忆/技能/密钥库

## 适用场景

- 让两个 AI 分别回答同一问题并对比意见
- 让一个 AI 检查另一个 AI 的改动后再合并 PR
- 同一对话中接力处理 Claude Code/Codex 的既有任务
- 从 Slack/GitHub issue 里点名房间里的 AI 处理事务

## 场景标签

`多智能体` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Put Claude, Codex, Gemini and Cursor in the same chat.** Say who you want by name, and they answer you and each ot
> L42: 1. Open Utazora and press **Add AI**. It finds the AI apps on your computer and connects the ones you pick. Each ke
> L173: |Agent protocols|MCP stdio · MCP tools · A2A|

## 星数曲线

```mermaid
xychart-beta
    title "utazora/utazora 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 252 --> 255
    line [253, 254, 254]
```

2026-12-30 253 → 2027-01-02 254（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d9bf6f00ee6c` · [字段定义](../../DATASET.md)*
