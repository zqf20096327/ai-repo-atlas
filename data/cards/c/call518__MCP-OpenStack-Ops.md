# call518/MCP-OpenStack-Ops

⭐ 54 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/call518/MCP-OpenStack-Ops) · [官网](https://deepwiki.com/call518/MCP-OpenStack-Ops) · 个人维护

**让 AI 助手通过自然语言查询和操作单个 OpenStack 项目的 MCP 服务器**

一个 MCP (Model Context Protocol) 服务器，将 Claude、Open WebUI 等 MCP 客户端的自然语言请求转换为 OpenStack API 调用并返回结果。提供 128 个工具（72 只读、56 管理），覆盖 Nova、Neutron、Cinder、Glance、Keystone、Heat、Octavia、Barbican、Gnocchi/Aodh。默认只读、单项目作用域，修改类工具需显式启用 ALLOW_MODIFY_OPERATIONS 才注册；Barbican 工具不接收或返回密钥 payload。可通过 PyPI、Docker Hub 与 Claude Desktop 扩展包安装。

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

- 128 个工具覆盖计算、网络、存储、镜像、身份、Heat、Octavia、Barbican 与遥测
- 默认只读且单项目作用域，写操作需显式启用后才会注册
- 支持 stdio 与 streamable-http 两种传输方式及 Claude Desktop 扩展包（.mcpb）
- 可选的 Rally 报告分析工具读取 JSON/HTML 任务报告并解释失败原因

## 适用场景

- 用自然语言查询 OpenStack 项目中的实例、网络、存储状态
- 通过对话生成并操作 Heat 自动伸缩栈（含 Octavia 负载均衡）
- 查询 Gnocchi 遥测时间序列查看资源 CPU 使用情况
- 在只读模式下向团队开放项目资源的查询入口

## 场景标签

 · 领域:云基础设施运维/MCP 工具

## 证据(README 行号)

> L5: > **MCP OpenStack Operations Server**: A comprehensive MCP (Model Context Protocol) server providing OpenStack proje
> L31: - **Broad coverage**: 128 tools (72 read-only, 56 management) for Nova,
> L27: - **Read-only by default**: tools that create, change or delete resources are

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-OpenStack-Ops 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-23", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 44 --> 55
    line [45, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-07 45 → 2026-12-07 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `60104e59bd2c` · [字段定义](../../DATASET.md)*
