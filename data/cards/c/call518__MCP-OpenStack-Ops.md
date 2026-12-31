# call518/MCP-OpenStack-Ops

⭐ 58 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/call518/MCP-OpenStack-Ops) · [官网](https://deepwiki.com/call518/MCP-OpenStack-Ops) · 组织维护

**让 AI 助手用自然语言查询与运维 OpenStack 项目的 MCP 服务器**

一个基于 FastMCP 的 OpenStack 运维 MCP 服务器，将自然语言请求转换为 OpenStack API 调用并返回结果，覆盖 Nova、Neutron、Cinder、Glance、Keystone、Heat、Octavia、Barbican 与 Gnocchi/Aodh 共 128 个工具（72 只读、56 管理）。默认只读且限定单项目，管理类工具仅在 ALLOW_MODIFY_OPERATIONS=true 时注册；支持 stdio 与 streamable-http 传输。提供 Claude Desktop 扩展包（.mcpb）、PyPI 与 Docker 部署方式，并可经 MCPO 以 OpenAPI 形式暴露工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个工具覆盖计算、网络、存储、镜像、身份、Heat 编排、负载均衡与遥测
- 默认只读、单项目作用域，写操作需显式启用并受 OpenStack policy 约束
- 提供 Claude Desktop .mcpb 扩展、PyPI、Docker Compose（含 OpenWebUI）多种接入方式
- Barbican 工具不接收或返回 secret payload，避免密钥内容进入 LLM

## 适用场景

- 用自然语言查询项目内实例、网络、存储状态
- 通过对话创建 Heat 自动伸缩栈与 Octavia 负载均衡器
- 运维团队只读接入，让非管理员查看资源与配额
- 分析 Rally 测试报告并定位负载失败原因

## 场景标签

 · 领域:云计算/基础设施运维

## 证据(README 行号)

> L5: > **MCP OpenStack Operations Server**: A comprehensive MCP (Model Context Protocol) server providing OpenStack proje
> L22: inspect and operate an OpenStack project in plain language. It is an
> L30: - **Broad coverage**: 128 tools (72 read-only, 56 management) for Nova,

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-OpenStack-Ops 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 50 --> 59
    line [51, 52, 53, 54, 55, 56, 57, 58, 58]
```

2026-12-02 51 → 2026-12-31 58（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e0d71296d912` · [字段定义](../../DATASET.md)*
