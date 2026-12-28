# call518/MCP-OpenStack-Ops

⭐ 58 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/call518/MCP-OpenStack-Ops) · [官网](https://deepwiki.com/call518/MCP-OpenStack-Ops) · 个人维护

**让 AI 助手经 MCP 用自然语言运维 OpenStack 项目的服务器**

一个 MCP 服务器，将 AI 客户端的自然语言请求转换为 OpenStack API 调用并返回结果，覆盖 Nova、Neutron、Cinder、Glance、Keystone、Heat、Octavia、Barbican 与 Gnocchi/Aodh 共 128 个工具（72 只读、56 管理）。默认只读，写操作工具仅在 ALLOW_MODIFY_OPERATIONS=true 时注册；每个服务器绑定单一 OpenStack 项目并校验资源归属。提供 Claude Desktop 扩展包（.mcpb）、Docker Compose 部署及 uvx/源码等多种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个 OpenStack 工具，覆盖计算、网络、存储、身份、Heat、负载均衡与遥测
- 默认只读且单项目作用域，写操作经安全门控注册
- 支持 stdio 与 streamable-http 传输，可接 Claude Desktop、OpenWebUI、Claude Code、Codex 等 MCP 客户端
- Barbican 工具不接收或返回密钥 payload，避免密钥材料进入 LLM

## 适用场景

- 用自然语言查询 OpenStack 项目的实例、网络、存储状态
- 通过对话创建带负载均衡与自动伸缩的 Heat 堆栈
- 查询 Gnocchi 遥测时间序列做资源监控
- 运维团队以只读模式向非管理员开放项目状态查询

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > **MCP OpenStack Operations Server**: A comprehensive MCP (Model Context Protocol) server providing OpenStack proje
> L23: inspect and operate an OpenStack project in plain language. It is an
> L27: - **Read-only by default**: tools that create, change or delete resources are

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-OpenStack-Ops 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 50 --> 59
    line [51, 52, 53, 54, 55, 56, 57, 58]
```

2026-11-29 51 → 2026-12-28 58（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7f2d0ada4ab6` · [字段定义](../../DATASET.md)*
