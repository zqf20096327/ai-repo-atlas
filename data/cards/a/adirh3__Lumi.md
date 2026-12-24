# adirh3/Lumi

⭐ 42 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**跨平台桌面 AI agent 应用，可接入已有 AI 账号**

基于 C#/.NET 与 Avalonia 的原生桌面 agent 应用，支持 Windows、macOS、Linux，并提供 Android APK 与移动网页端 companion。用户可接入 GitHub Copilot、ChatGPT 登录、API key（OpenRouter、Microsoft Foundry 等）或本地模型服务器；agent 运行时由 Microsoft Copilot SDK 提供。功能覆盖代码/文件/文档/网页操作、流式工具活动展示、项目与技能组织、MCP 连接器、图像生成、后台任务及跨设备续接对话。桌面安装包为 self-contained，无需 .NET SDK；从源码构建则需 .NET SDK 与 Git。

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

- 支持四种接入路径：GitHub Copilot、ChatGPT 登录、API providers、本地模型（Ollama/LM Studio）
- Windows/macOS/Linux 原生安装包（self-contained，无需 .NET SDK）
- Android APK 与移动网页端可配对续接桌面对话与后台任务
- MCP 连接器、插件、skills 与 custom agents，工具审批与可选 Copilot 本地 OS 沙箱

## 适用场景

- 在桌面端用已有的 Copilot/ChatGPT 订阅执行代码修改与文件任务
- 从手机继续桌面端未完成的 agent 任务
- 接入本地模型服务器运行 agent
- 通过 MCP 连接器把自有服务接入聊天工作流

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the agent runtime.
> L154: - **Work on real tasks:** ask for code changes, shell commands, research or files,

## 星数曲线

```mermaid
xychart-beta
    title "adirh3/Lumi 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 43
    line [32, 33, 34, 33, 32, 33, 34, 35, 37, 38, 39, 40, 42, 42]
```

2026-11-25 32 → 2026-12-24 42（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `95ac7b747767` · [字段定义](../../DATASET.md)*
