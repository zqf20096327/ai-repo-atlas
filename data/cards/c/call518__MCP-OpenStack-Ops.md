# call518/MCP-OpenStack-Ops

⭐ 59 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/call518/MCP-OpenStack-Ops) · [官网](https://deepwiki.com/call518/MCP-OpenStack-Ops) · 组织维护

**让 AI 助手经 MCP 检查与运维 OpenStack 项目的工具服务器**

一个 MCP（Model Context Protocol）服务器，把 AI 助手的自然语言请求转换为 OpenStack API 调用并返回结果，覆盖 Nova、Neutron、Cinder、Glance、Keystone、Heat、Octavia、Barbican、Gnocchi/Aodh 等服务，共 128 个工具（72 只读、56 管理）。默认只读且限定单项目作用域，修改类工具需显式开启 ALLOW_MODIFY_OPERATIONS 后才注册；提供 Claude Desktop .mcpb 安装包、Claude Code CLI、Docker Compose（含 OpenWebUI）等多种接入方式，支持 stdio 与 streamable-http 传输。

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

- 128 个工具覆盖计算、网络、存储、镜像、身份、Heat 编排、Octavia 负载均衡与遥测
- 默认只读、单项目作用域，写操作需显式开启并受 OpenStack policy 约束
- Barbican 工具不接受/返回密钥 payload，密钥材料不进入 LLM
- 支持 Claude Desktop (.mcpb)、Claude Code、OpenWebUI/Docker、Codex 等多种客户端接入

## 适用场景

- 用自然语言查询 OpenStack 项目的实例、网络、存储与集群状态
- 通过对话创建 Heat 自动伸缩栈与 Octavia 负载均衡器
- 以只读方式对项目资源做监控、用量统计与配额排查
- 在 OpenWebUI 中为运维团队提供多用户接入入口

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > **MCP OpenStack Operations Server**: A comprehensive MCP (Model Context Protocol) server providing OpenStack proje
> L22: inspect and operate an OpenStack project in plain language. It is an
> L30: - **Broad coverage**: 128 tools (72 read-only, 56 management) for Nova,

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-OpenStack-Ops 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 51 --> 59
    line [52, 53, 54, 55, 56, 57, 58, 58]
```

2026-12-04 52 → 2027-01-02 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e615d80e4939` · [字段定义](../../DATASET.md)*
