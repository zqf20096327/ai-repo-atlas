# micro/mu

⭐ 446 · Go · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**自托管个人 AI 工作区：运行应用、agent 与工作流**

以单个 Go 二进制运行的自托管个人工作区，托管应用、agent、工作流及其服务。Home 提供个人信息面板（Feed、Inbox、Calendar），Studio 用于构建、测试和发布应用及管理工作流。内置 Micro 助手，agent 通过指令和被授权的服务工具处理请求；工作流以 Markdown 定义并由 agent 按需或定时执行，结果送入 Inbox。服务通过 HTTP API 与 MCP 暴露，提供 TypeScript/Python SDK。核心工具与邮件功能无需 AI 模型即可使用，采用 GNU AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Go 二进制自托管运行，含账户、数据与共享 Web 界面
- 工作流以可移植 Markdown 定义，支持按需或定时执行
- 服务通过 HTTP API 与 MCP 端点开放，附 /tools 与 /api 页面
- 提供 TypeScript 与 Python SDK 及 Apps SDK

## 适用场景

- 自托管一个集中使用应用与 agent 的个人工作区
- 用 Studio 创建并发布小型应用与工作流模板
- 通过 MCP 将外部助手接入自己的服务工具
- 整合邮件、日程、任务等日常信息服务

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mu is a personal AI workspace for building and using apps, agents and workflows. It runs on an open source, self-hos
> L23: |Agents|Talk to Micro and other agents, track delegated work and schedule prompts.|
> L40: want to use the assistant. Reading mail and using the core tools do not require

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 443 --> 447
    line [444, 445, 446, 446]
```

2026-12-16 444 → 2026-12-20 446（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9c6aa54b5596` · [字段定义](../../DATASET.md)*
