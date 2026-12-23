# micro/mu

⭐ 447 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**自托管的个人 AI 工作台：托管应用、代理与助手**

以单个 Go 二进制运行的自托管个人 AI 工作区，包含 Home（Feed/Inbox/Calendar 个人空间）与 Studio（构建、测试、发布应用与管理代理）两部分，共同托管应用、代理、工作流与服务（邮件、日历、任务、文档、搜索）。代理使用指令与被授权的服务工具完成任务，工作流以 Markdown 定义并可定时执行。核心工具与读邮件不依赖 AI 模型，使用助手需另行配置模型提供方；服务通过 HTTP API 与 MCP 暴露，提供 TypeScript/Python SDK。许可证为 GNU AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制自托管，Home/Studio 共享应用、代理与服务
- 代理工作流以 Markdown 定义，可按需或定时运行并将结果送入 Inbox
- 服务通过 HTTP API 与 /mcp 端点暴露，附 TypeScript/Python SDK
- 支持配置 Anthropic、Gemini、OpenRouter 或本地 OpenAI 兼容服务器作为模型提供方

## 适用场景

- 搭建一个由自己掌控的个人 AI 工作区，托管邮件、日历与代理任务
- 在 Studio 中创建代理和应用并管理工作流模板
- 通过 MCP 将外部助手接入自己的服务与工具

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Micro is your personal AI workspace: open-source, self-hostable software with apps, services and an assistant that w
> L23: |Agents|Talk to Micro and other agents, track delegated work and schedule prompts.|
> L43: **Choose your AI:** Anthropic, Atlas Cloud, Google Gemini, OpenRouter, AI/ML API

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 443 --> 448
    line [444, 445, 446, 447, 447]
```

2026-12-16 444 → 2026-12-23 447（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `feb3b58b820c` · [字段定义](../../DATASET.md)*
