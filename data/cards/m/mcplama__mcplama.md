# mcplama/mcplama

⭐ 27 · JavaScript · AGPL-3.0 · 推送 2026-11-18 · [GitHub](https://github.com/mcplama/mcplama) · [官网](https://mcplama.com) · 个人维护

**自托管 MCP 网关：为 AI 代理集中管控服务器接入与凭证**

MCPlama 是一个开源、自托管的 MCP 网关与治理平台：将本地和远程 MCP 服务器集中注册，向 MCP 兼容客户端发放带访问控制权的连接 URL，由网关校验令牌、检查访问策略、代管 OAuth/API 凭证并将请求代理到目标服务器。功能覆盖服务器目录与生命周期管理、用户/组/授权管理、Permission Map 可视化、MCP 调用活动与审计日志；多容器部署中由独立 broker 进程启动 MCP 服务器容器，且仅 broker 持有 Docker socket。通过 Docker 运行，提供 setup 向导与本地评估路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集中注册 MCP 服务器并签发用户级受控连接 URL
- 凭证托管：OAuth/API 凭证由网关代管，代理时使用
- 访问策略检查与调用活动、管理审计日志记录
- Permission Map 可视化用户/连接/服务器/工具权限关系

## 适用场景

- 为多个 AI 客户端统一接入 MCP 服务器而不分发底层凭证
- 集中审批、撤销代理对 MCP 工具的访问权限
- 审计代理的 MCP 调用与服务器配置变更

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: MCPlama is an open-source, self-hosted **MCP gateway and governance platform**. It gives AI agents and MCP-compatib
> L14: Instead of configuring every client with direct server access and credentials, register MCP servers in MCPlama and 

## 星数曲线

```mermaid
xychart-beta
    title "mcplama/mcplama 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 23 --> 28
    line [24, 25, 27, 27]
```

2026-11-21 24 → 2026-12-20 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `585a0aa21d6e` · [字段定义](../../DATASET.md)*
