# adirh3/Lumi

⭐ 43 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**开源桌面 AI agent，可接入已有 AI 账户或本地模型**

基于 C#/.NET 与 Avalonia 的跨平台桌面 agent 应用，覆盖 Windows、macOS 与 Linux，附 Android 与移动网页伴生端。用户将代码、文件、文档与网页任务交给 agent 执行，默认 agent 运行时为 Microsoft Copilot SDK，可切换 Claude Code 等 ACP 兼容 agent。支持流式输出、工具审批、Copilot 本地 OS 沙箱、MCP 连接器、后台任务与跨设备接续。提供自包含安装包；聊天需接入 AI 账户或模型端点，使用量按各提供商计费。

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

- 默认运行时为 Microsoft Copilot SDK，可切换 Claude Code 等 ACP 兼容 agent
- 支持 GitHub Copilot、ChatGPT 计划登录、API 密钥（含 OpenRouter）及 Ollama/LM Studio 本地模型多种接入
- 跨设备接续：Android APK 与移动 PWA 通过二维码配对桌面
- MCP 连接器、自定义 agent、skills 与 memories 上下文管理

## 适用场景

- 在桌面端让 agent 执行代码修改与 shell 命令
- 复用已有的 Copilot/ChatGPT/Claude 订阅接入 agent
- 从手机继续桌面上的对话与后台任务
- 用本地模型服务器驱动桌面 agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the default agent runtime.
> L193: |Local models, such as Ollama or LM Studio|Run a compatible model server yourself and select a model with suitable

## 星数曲线

```mermaid
xychart-beta
    title "adirh3/Lumi 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 31 --> 44
    line [32, 33, 34, 35, 37, 38, 39, 40, 42, 43, 43]
```

2026-11-29 32 → 2026-12-28 43（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2ea06a5c346f` · [字段定义](../../DATASET.md)*
