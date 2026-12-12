# olo-labs/olo-toolgate

⭐ 11 · Java · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/olo-labs/olo-toolgate) · [官网](https://ololabs.org/) · 组织维护

**自托管的 AI agent 编排与受管控工具执行平台**

由两个组件构成：OLO Orchestration 运行配置了 agent、模型和触发器的 bot；OLO ToolGate 控制哪些身份可在哪些设备与资源上使用哪些工具，控制台提供编目、访问审查与执行历史。本地部署包含 Gateway、Control、控制台与 SQLite、LangGraph 运行时和 Device 三个核心服务。支持导入导出 .olo 可移植 bot 包、MCP 服务器接入、审批与审计。当前为 beta 软件，生产部署需外部身份、数据库、TLS 与密钥托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ToolGate 按身份、设备、资源范围管控工具执行权限
- 支持 .olo bot 包导入导出与就绪检查后发布
- 接入受管控的上游 MCP 服务器与工具目录
- 提供配置审查、审批、执行证据与审计

## 适用场景

- 企业内部为 agent 工具调用建立权限审批与审计流程
- 本地运行演示 bot 处理文本摘要与多 agent 事件评估
- 向注册设备分发签名工具包并管理文件触发器

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source, self-hosted orchestration and governed tool execution for AI agents.
> L9: **OLO Orchestration** runs bots with configured agents, models and triggers.
> L149: |Tools, packages and MCP servers|Tool catalog, Tool Builder, server packages and governed upstream MCP servers|

## 星数曲线

```mermaid
xychart-beta
    title "olo-labs/olo-toolgate 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-10 11 → 2026-12-12 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ac5b82c059c5` · [字段定义](../../DATASET.md)*
