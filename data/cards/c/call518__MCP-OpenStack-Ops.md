# call518/MCP-OpenStack-Ops

⭐ 51 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/call518/MCP-OpenStack-Ops) · [官网](https://deepwiki.com/call518/MCP-OpenStack-Ops) · 个人维护

**让 AI 助手用自然语言管理 OpenStack 项目的 MCP 服务器**

基于 FastMCP 的 MCP 服务器，将自然语言请求转换为 OpenStack API 调用并返回结果，覆盖 Nova、Neutron、Cinder、Glance、Keystone、Heat、Octavia、Barbican 与 Gnocchi/Aodh 共 128 个工具（72 只读、56 管理）。默认只读、单项目作用域，修改类工具须通过 ALLOW_MODIFY_OPERATIONS 显式启用；Barbican 工具不接收/返回密钥明文。提供 Claude Desktop 扩展包（.mcpb）、Docker Compose（含 OpenWebUI 与 MCPO）、uvx 与源码等多种接入方式，发布于 PyPI 与 Docker Hub。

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

- 128 个 OpenStack 工具，覆盖计算、网络、存储、身份、Heat、Octavia、Barbican、遥测
- 默认只读且单项目作用域，写操作需显式启用并受 OpenStack policy 约束
- 支持 stdio 与 streamable-http 两种传输，Bearer 认证与 HTTPS 暴露选项
- README 给出纯自然语言创建 Heat 自动伸缩栈的完整示例流程

## 适用场景

- 用自然语言查询项目内实例、网络、存储与配额状态
- 通过 AI 助手创建和管理 Heat 栈、Octavia 负载均衡器
- 用 Gnocchi 查询资源遥测时间序列并生成报告
- 让非管理员团队通过只读视图巡检云资源

## 场景标签

 · 领域:云计算/基础设施运维

## 证据(README 行号)

> L5: > **MCP OpenStack Operations Server**: A comprehensive MCP (Model Context Protocol) server providing OpenStack proje
> L29: - **Broad coverage**: 128 tools (72 read-only, 56 management) for Nova,
> L116: Requirements: Git, Docker with the Compose plugin, and a model provider for

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-OpenStack-Ops 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-12-01"]
    y-axis "stars" 44 --> 52
    line [45, 47, 48, 45, 49, 50, 51, 51]
```

2026-10-29 45 → 2026-12-01 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1de59d0aca37` · [字段定义](../../DATASET.md)*
