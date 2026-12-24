# adirh3/Lumi

⭐ 42 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**开源桌面 AI agent：接入你已有的 AI 账户处理任务**

基于 C#/.NET 与 Avalonia 的原生桌面 agent 应用，覆盖 Windows/macOS/Linux，附 Android 与移动 Web 伴侣端。通过 Microsoft Copilot SDK 提供的 agent runtime 执行任务，可操作代码、文件、文档与网页，支持流式回复、工具审批、MCP 连接器、技能/自定义 agent/记忆、后台任务，以及从手机接续桌面会话。需配置 AI 账户或模型端点，用量按所选 provider 计费。MIT 许可，提供安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub Copilot SDK 提供 agent runtime，支持 GitHub Copilot/ChatGPT 登录/API/本地模型多种接入
- MCP 连接器与插件、技能、自定义 agent 和记忆机制
- Android APK 与 PWA 伴侣端，可在手机上接续桌面会话
- 工具审批与可选 Copilot 本地 OS 沙箱执行命令

## 适用场景

- 在桌面上让 agent 执行代码修改、shell 命令和文件整理
- 复用已有的 GitHub Copilot 或 ChatGPT 订阅驱动 agent
- 出门后用手机继续查看和推进桌面上的任务
- 通过 MCP 把自己的服务接入桌面 agent

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the agent runtime.
> L141: - **Work on real tasks:** ask for code changes, shell commands, research or files,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a6679d0aa783` · [字段定义](../../DATASET.md)*
