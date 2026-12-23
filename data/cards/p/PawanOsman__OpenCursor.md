# PawanOsman/OpenCursor

⭐ 6,055 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/PawanOsman/OpenCursor) · [官网](https://marketplace.visualstudio.com/items?itemName=pkrd.ocursor) · 个人维护

**开源 AI 编程 agent：VS Code 扩展与桌面应用，接多模型**

OpenCursor 是开源 AI 编程 agent，以 VS Code 扩展与独立 Electron 桌面应用两种形式分发，共享同一 agent 核心与聊天界面。用户自备模型：账号登录、自有 API key 或 Ollama/llama.cpp 本地推理。agent 在工作区内读写文件、搜索代码、运行终端命令，用户可逐文件审查并保留或撤销改动。提供语义代码搜索、文档索引、MCP 服务器与 hooks、子代理、Docker 执行与 Git worktree 等扩展机制，权限模型支持按会话配置审批级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VS Code 扩展与 Electron 桌面应用共享同一 agent 核心
- 支持账号登录、API key 及 Ollama/llama.cpp 本地模型，多凭证负载均衡与故障转移
- 本地嵌入的语义代码搜索与 @Docs 文档索引
- 审批模式、工作区信任、emergency stop 等安全控制

## 适用场景

- 在 VS Code 中用自选模型进行工作区感知的 agentic 编程
- 用本地模型在桌面应用中执行长时 agent 任务
- 通过 MCP 与 hooks 为 agent 扩展工具与生命周期脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **OpenCursor is an open-source AI coding agent.** You bring the model (an account, your own API keys, or a local mo
> L22: It ships in two forms that share the same agent core and the same chat interface:
> L96: |**Accounts**|Claude Code, OpenAI Codex, Google Antigravity, Gemini CLI, GitHub Copilot, Kiro, Kimi Code and more, 

## 星数曲线

```mermaid
xychart-beta
    title "PawanOsman/OpenCursor 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6046 --> 6056
    line [6047, 6048, 6050, 6051, 6049, 6050, 6051, 6050, 6048, 6049, 6051, 6053, 6054, 6053, 6052, 6055, 6055]
```

2026-11-24 6,047 → 2026-12-23 6,055（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `219bf5b804ab` · [字段定义](../../DATASET.md)*
