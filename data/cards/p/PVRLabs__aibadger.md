# PVRLabs/aibadger

⭐ 111 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PVRLabs/aibadger) · [官网](https://pvrlabs.xyz/aibadger/) · 组织维护

**为开发者从本地 Git 仓库提取聚焦上下文供 AI 聊天审查代码**

本地优先的代码审查与上下文工具，提供 VS Code 扩展与 CLI 两种形式。它从 Git 变更中提取聚焦的仓库上下文并生成审查请求，由用户复制粘贴到已有的 AI 聊天（ChatGPT、Claude、Gemini、Grok 或本地模型）中使用；不连接仓库、不需要 API key、不上传与遥测。还提供 Map/Extract 两阶段工作流用于架构探索、badger map 生成本地离线 HTML 仓库地图，以及 badger-review/handoff 技能用于编码 agent 会话交接。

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

- 本地准备聚焦上下文，无 API key、无自动上传、无遥测
- VS Code 扩展与 CLI 双形态，复制粘贴接入任意 AI 聊天
- Map/Extract 两阶段工作流：仓库概览加按需提取文件上下文
- badger map 生成本地离线交互式 HTML 仓库地图

## 适用场景

- 让另一个 AI 独立审查 Codex/Cursor 等编码 agent 的改动
- 复用已有的 ChatGPT/Claude 订阅做代码审查而无需 API 集成
- 用相关文件替代整仓库倾倒，节省聊天 token
- 在注重隐私或使用本地模型的场景下控制分享内容

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # AI Badger - Local AI Code Review & Context Tool
> L9: **No API keys | No automatic uploads | No telemetry | Works with any AI chat**
> L57: - **Developers working with substantial repository context.** Share relevant files instead of dumping entire projec

## 星数曲线

```mermaid
xychart-beta
    title "PVRLabs/aibadger 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 93 --> 110
    line [94, 95, 96, 98, 100, 101, 100, 101, 109, 109]
```

2026-12-04 94 → 2027-01-02 109（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f413ea21760d` · [字段定义](../../DATASET.md)*
