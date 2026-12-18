# micro/mu

⭐ 446 · Go · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**自托管的个人 AI 工作台：运行应用、Agent 与工作流**

Mu 以单个 Go 二进制运行，托管账户、数据与共享 Web 界面，包含 Home（个人工作台、Feed、收件箱）与 Studio（构建、测试、发布应用与工作流）两部分。内置 Micro 助手，可配置带许可工具的其他 Agent；服务层提供邮件、日历、任务、文件、搜索等工具，通过 HTTP API 与 MCP 暴露并提供 TypeScript/Python SDK。核心工具与读邮件无需模型，使用助手时需自行接入模型提供方。许可证为 GNU AGPL v3。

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

- 单个 Go 二进制自托管运行时，托管账户、数据与 Web 界面
- Studio 中构建、测试、迭代并发布应用；工作流以 Markdown 定义
- 服务通过 HTTP API 与 /mcp 端点暴露，按账户权限控制
- 提供 TypeScript 与 Python SDK 及 Apps SDK

## 适用场景

- 自托管一个统一使用应用与 Agent 的个人工作台
- 用 Studio 组合应用、Agent 与可复用工作流
- 通过 MCP 将外部助手接入自己的工作区服务

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mu is a personal AI workspace for building and using apps, agents and workflows. It runs on an open source, self-hos
> L17: |Studio|Build, test, iterate and publish apps; create agents and manage workflows.|
> L49: - **Agents** use instructions and permitted service tools to help with requests.

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 443 --> 446
    line [444, 445]
```

2026-12-16 444 → 2026-12-18 445（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df1e50dc5997` · [字段定义](../../DATASET.md)*
