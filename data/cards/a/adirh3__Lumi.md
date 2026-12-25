# adirh3/Lumi

⭐ 42 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**跨平台桌面 AI agent 应用：接入用户已有的 AI 账户执行任务**

基于 C#/.NET 与 Avalonia 构建的桌面 agent 应用，支持 Windows、macOS 与 Linux，并带 Android 伴侣应用与移动网页端。用户可连接 GitHub Copilot、ChatGPT 计划登录、API key（含 OpenRouter、Microsoft Foundry）或本地模型服务器作为模型来源；agent 运行时由 Microsoft Copilot SDK 提供。功能包括代码修改、shell 命令执行、文件与网页操作、图像生成、MCP 连接器、后台任务、工具审批机制以及跨设备从手机继续对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 AI 接入路径：GitHub Copilot、ChatGPT 登录、API provider、本地模型
- 工具审批机制，可选 Copilot 本地 OS 沙箱执行命令
- Android 伴侣应用与移动网页端，通过 Tailscale/Dev Tunnel/局域网配对
- 支持 MCP 连接器、技能、自定义 agent 与记忆

## 适用场景

- 用已有的 Copilot 或 ChatGPT 账户在桌面执行代码与文件任务
- 通过 Ollama/LM Studio 本地模型驱动桌面 agent
- 从手机继续桌面端正在进行的对话与后台任务
- 通过 MCP 连接器把自有服务接入 agent 工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the agent runtime.
> L154: - **Work on real tasks:** ask for code changes, shell commands, research or files,

## 星数曲线

```mermaid
xychart-beta
    title "adirh3/Lumi 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 31 --> 43
    line [33, 34, 33, 32, 33, 34, 35, 37, 38, 39, 40, 42, 42]
```

2026-11-26 33 → 2026-12-25 42（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `957316cd5890` · [字段定义](../../DATASET.md)*
