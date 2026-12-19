# micro/mu

⭐ 446 · Go · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**个人 AI 工作台：托管应用、代理与工作流的运行时**

Mu 是一个可自托管的个人 AI 工作区平台，由 Home（使用应用、与代理对话、收件箱与日历）和 Studio（构建、测试、发布应用，创建代理与管理工作流）组成。以单个 Go 二进制运行，托管账户、数据与共享 Web 界面；服务层提供邮件、事件、任务、文档、搜索等工具，代理基于指令与被授权的服务工具执行请求，工作流以可移植 Markdown 定义。服务通过 HTTP API 与 MCP 暴露，提供 TypeScript/Python SDK 与 Apps SDK；默认助手 Micro 需配置模型提供商后可用，读邮件等核心工具不依赖 AI 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Home + Studio 双端：使用与构建应用、代理、工作流
- 单 Go 二进制自托管，服务经 HTTP API 与 /mcp 暴露
- 工作流以可移植 Markdown 定义，支持按需或定时运行
- 提供 TypeScript/Python SDK 与 Agent 集成指南

## 适用场景

- 自托管一个整合邮件、任务与代理助手的个人工作区
- 在 Studio 中构建并发布自己的应用与代理
- 把外部助手通过 MCP 接入工作区服务

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mu is a personal AI workspace for building and using apps, agents and workflows. It runs on an open source, self-hos
> L7: **Home** is your personal workspace for using apps, asking agents and keeping up with your day. **Studio** is the co

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 443 --> 447
    line [444, 445, 446]
```

2026-12-16 444 → 2026-12-19 446（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `464d95b30c26` · [字段定义](../../DATASET.md)*
