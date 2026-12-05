# alDuncanson/Handler

⭐ 47 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/alDuncanson/Handler) · [官网](https://handler.alduncanson.com) · 个人维护

**面向工程师的终端 A2A 协议客户端**

为构建、测试和运维 agentic 系统的软件工程师提供的 A2A 协议客户端，提供交互式 TUI、支持结构化输出的可脚本化 CLI，以及可供其他 agent 接入 A2A 服务的 MCP server。支持全局与仓库级 A2A server 配置，认证方式覆盖 bearer、API key、HTTP Basic、mTLS、OAuth2 client credentials 与 OpenID Connect；支持流式回复、任务管理与推送通知，凭据仅保存在用户配置的源地址。通过 PyPI 以 uv/pipx/pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI、CLI 与 MCP server 三种使用形态
- 支持 JSON-RPC 与 HTTP+JSON，gRPC 需 `grpc` extra
- 6 种认证方式与全局/仓库级 server 配置
- 任务列表、取消、重订阅与本地 webhook 接收器

## 适用场景

- 在终端调试和操作 A2A agent 服务
- 脚本化向 A2A agent 发送消息并流式获取回复
- 让其他 agent 通过 MCP server 接入 A2A 服务

## 场景标签

 · 领域:开发者工具/agent基础设施

## 证据(README 行号)

> L13: Handler is an open-source A2A protocol
> L14: client for software engineers building, testing, and operating agentic systems.
> L16: MCP server that lets other agents integrate with A2A services directly. Handler

## 星数曲线

```mermaid
xychart-beta
    title "alDuncanson/Handler 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-05"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-02 46 → 2026-12-05 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `89f123c9f92b` · [字段定义](../../DATASET.md)*
