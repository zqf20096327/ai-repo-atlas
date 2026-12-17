# micro/mu

⭐ 444 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**个人 AI 工作室：自托管构建、使用和发布 AI 应用与 agent**

Mu 以单个 Go 二进制运行，托管账户、数据与共享 Web 界面，包含首页仪表盘、邮件、日历、任务、文档、聊天等服务，以及可创建、导入或安装的应用目录和可配置的 agent（默认助手为 Micro）。核心服务（如读邮件）不依赖 AI 模型，接入模型提供商后即可使用助手。服务通过 HTTP API 和 MCP 暴露，提供 TypeScript/Python SDK 与 Apps SDK，可自托管或使用 micro.mu 托管版，许可证为 GNU AGPL v3。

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

- 单 Go 二进制自托管，含首页/应用/agent/收件箱/服务/Studio 六大区域
- 服务通过 HTTP API 与 MCP 暴露，可用受限 Services token 接入外部助手
- 提供 TypeScript/Python SDK 与 Apps SDK，支持应用的构建、测试与发布
- 读邮件等核心工具不要求接入 AI 模型

## 适用场景

- 自托管一个集成邮件、日历、文件的个人工作台
- 配置 agent 并限定其可调用的服务工具
- 构建并发布小型 web 应用到应用目录
- 通过 MCP 将自己的外部助手接入 Mu 的服务

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L70: Services are available through HTTP APIs and MCP, with account permissions
> L71: applied to calls. Connect external assistants to `/mcp` using a Services token
> L76: - TypeScript and Python SDKs — call Mu from your software.

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 443 --> 445
    line [444, 444]
```

2026-12-16 444 → 2026-12-17 444（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `68427aed2d54` · [字段定义](../../DATASET.md)*
