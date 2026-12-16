# adirh3/Lumi

⭐ 39 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**开源桌面 AI 代理：接 Copilot/ChatGPT/API/本地模型执行任务**

基于 C#/.NET 与 Avalonia 的桌面代理应用，支持 Windows、macOS 与 Linux，另有 Android 伴生客户端与移动网页端。用户可让代理处理代码、文件、文档与网页任务，并通过项目、skills、自定义代理与 memories 组织上下文；支持流式回复、工具活动展示、MCP 连接器、图像生成、后台任务与手机续接会话。代理运行时由 Microsoft Copilot SDK 提供；会话与设置存于本地，但模型请求可向所用服务发送上下文；可执行命令与修改文件，需用户审批与备份。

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

- 接入 GitHub Copilot、ChatGPT 登录、API 提供商（OpenRouter、Microsoft Foundry）与本地模型（Ollama、LM Studio）
- MCP 连接器与插件、图像生成、后台任务、Android 伴生客户端续接会话
- 通过 skills、自定义代理与 memories 复用上下文；工具审批与 Copilot 本地 OS 沙箱
- Windows-only 桌面 UI 自动化与嵌入式浏览器等计算机使用工具

## 适用场景

- 用已有的 Copilot 订阅或 API key 在桌面执行代码与文件任务
- 从手机继续桌面上的对话与后台任务
- 通过 MCP 连接器接入自己选用的服务
- 搭配 Ollama 或 LM Studio 的本地模型运行代理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L7: native desktop application for **Windows, macOS and Linux**, built with C#/.NET
> L8: and Avalonia, with an Android and mobile web companion.
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the agent runtime.

## 星数曲线

```mermaid
xychart-beta
    title "adirh3/Lumi 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 33, 34, 33, 32, 33, 34, 35, 37, 38, 39, 39]
```

2026-11-17 29 → 2026-12-16 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1930575f0701` · [字段定义](../../DATASET.md)*
