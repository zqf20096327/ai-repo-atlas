# adirh3/Lumi

⭐ 43 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/adirh3/Lumi) · [官网](https://letlumi.com) · 个人维护

**开源桌面 AI agent：让用户用已有 AI 账户/本地模型操作电脑任务**

基于 C#/.NET 与 Avalonia 的原生桌面应用，覆盖 Windows、macOS、Linux，并配 Android APK 与移动 Web 伴侣端。用户可指派代码修改、shell 命令、文件与研究类任务，会话内可见流式回复与工具调用过程；支持 MCP 连接器、项目/skills/记忆组织上下文、后台任务，以及多台电脑配对与手机续聊。默认 agent 运行时为 Microsoft Copilot SDK；AI 用量取决于所接入账户的计划与计费。桌面包自带运行时，无需 .NET SDK。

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

- 接入 GitHub Copilot、ChatGPT 计划、Claude/Gemini agent、API 提供商或本地模型（Ollama/LM Studio）
- MCP 连接器、自定义 agent、skills 与记忆的上下文机制
- 桌面间配对与 Android/移动 Web 伴侣端续聊
- Copilot 本地 OS 沙箱运行项目命令与工具审批控制

## 适用场景

- 在桌面端用已有 Copilot/ChatGPT 账户执行代码与文件任务
- 通过手机伴侣端在移动场景继续桌面会话
- 用本地模型运行需要工具调用的桌面 agent

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source agent for your desktop. It works with the AI you already have.**
> L9: The Microsoft Copilot SDK, formerly the GitHub Copilot SDK, supplies the default agent runtime.
> L8: and Avalonia, with an Android and mobile web companion.

## 星数曲线

```mermaid
xychart-beta
    title "adirh3/Lumi 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 33 --> 44
    line [34, 35, 37, 38, 39, 40, 42, 43, 43]
```

2026-12-04 34 → 2027-01-02 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ae977801e555` · [字段定义](../../DATASET.md)*
