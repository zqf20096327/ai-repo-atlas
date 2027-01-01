# ashita-ai/tessera

⭐ 16 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ashita-ai/tessera) · [官网](https://ashita-ai.github.io/tessera/) · 组织维护

**服务契约协调工具：让开发者和 AI agent 在发布前发现破坏性变更**

Tessera 将代码、API 契约与线上流量映射起来，追踪服务间调用关系，在变更合入前识别破坏性改动并定位受影响的消费者。以单一静态 Go 二进制发布，内置 React + D3 UI、OpenAPI/gRPC/GraphQL/SLO 原生差异引擎、内嵌 MCP 服务器和可选 OpenTelemetry 接收器。本地零配置即可运行；通过 `tessera serve`（SQLite 或 PostgreSQL）可部署为共享注册表，支持跨仓库消费者追踪、漂移与影子 API 检测、原子 ChangeSets 和签名发布门。另提供 GitHub Action 在 PR 中发布评论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态 Go 二进制，本地零配置运行（无服务器、数据库或运行中的应用依赖）
- 内嵌 MCP 服务器：本地 stdio 8 个工具、共享注册表 9 个工具，供 AI coding agent 调用
- OpenAPI/gRPC/GraphQL/SLO 四类协议原生差异引擎
- 共享注册表模式支持漂移检测、影子/僵尸 API 识别与原子 ChangeSets

## 适用场景

- 提交变更前确认会影响哪些下游服务消费者
- 让 Claude Code/Cursor 等 agent 通过 MCP 追踪调用链并审查 diff
- 在 CI 中通过 GitHub Action 检查 PR 的破坏性变更
- 部署共享注册表协调多仓库团队的契约冻结与发布门

## 场景标签

 · 领域:开发者工具/API 治理

## 证据(README 行号)

> L12: **Tessera maps service calls across code, API contracts, and live traffic so developers and coding agents can catch
> L49: ## MCP for AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "ashita-ai/tessera 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3480f87da338` · [字段定义](../../DATASET.md)*
