# micro/mu

⭐ 447 · Go · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**自托管个人 AI 工作台：托管应用、Agent 与服务**

以单个 Go 二进制运行的自托管个人 AI 工作区：Home 提供个人工作台（Feed、Inbox、Calendar），Studio 用于构建、测试和发布应用及管理 Agent 与工作流。核心服务包括邮件（可连接 Gmail）、聊天、任务、文档、文件与搜索，读取邮件和使用核心工具不依赖 AI 模型；Agent 通过指令和被许可的服务工具执行请求与定时任务。服务通过 HTTP API 与 MCP 开放，提供 TypeScript/Python SDK 与 Apps SDK，也提供 micro.mu 托管版。许可为 GNU AGPL v3。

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

- 单个 Go 二进制自托管，含 web 界面与账户系统
- Agent 执行可复用工作流（Markdown 定义，按需或定时运行），结果送达 Inbox
- 服务通过 HTTP API 与 /mcp 开放，附 TypeScript/Python SDK 与 Apps SDK
- 读邮件与核心工具使用不需要 AI 模型，模型提供者可选接入

## 适用场景

- 自托管一个整合邮件、日历、任务的个人工作台
- 创建 Agent 与工作流自动化日常事务并按计划运行
- 通过 MCP/SDK 把自己的应用或外部助手接入服务

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Micro is your personal AI workspace: open-source, self-hostable software with apps, services and an assistant that w
> L54: - **Agents** use instructions and permitted service tools to help with requests.
> L78: Services are available through HTTP APIs and MCP, with account permissions

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 443 --> 448
    line [444, 445, 446, 447]
```

2026-12-16 444 → 2026-12-22 447（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `04494d14420d` · [字段定义](../../DATASET.md)*
