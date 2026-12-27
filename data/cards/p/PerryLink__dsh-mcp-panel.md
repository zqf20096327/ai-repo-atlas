# PerryLink/dsh-mcp-panel

⭐ 102 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**为 DSH 宿主提供的 MCP 服务器管理与诊断控制台插件**

运行于 DeepSeek Harness（DSH）Web GUI 的社区插件，构建在官方 dsh-mcp-manager/mcp-client 之上：提供 /mcp 命令查看各服务器连接状态、健康诊断与自愈建议，Settings 表单对 config.servers 做增删改（写入默认关闭，经审批、自动备份、loader 复验与回滚），并经官方 ctx.tools.execute() 管线隔离试用工具，结果不进入模型上下文。要求 DSH 0.4.0-alpha 与 Node 24.9+，经 dsh plugin 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /mcp 命令族：状态摘要、工具清单、健康诊断、连通性探测、工具试用调用
- config.servers 的 Settings CRUD，含 revision 冲突检测、自动备份与失败回滚
- OAuth 授权管理与 ${credential:REF} 凭据引用，渲染前统一脱敏
- 写入默认关闭，试用与面板输出不注入模型上下文

## 适用场景

- 在 DSH Web GUI 中集中观测 MCP 服务器连接健康并排查故障
- 通过表单安全地增删改 MCP 服务器配置与管理 OAuth
- 在不污染模型上下文的前提下试用 MCP 工具调用

## 场景标签

 · 领域:AI 基础设施/MCP 管理

## 证据(README 行号)

> L24: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 
> L131: - **不适用边界（Non-goals）**：不取代官方 MCP client/manager 传输与协议实现；不包装工具注册表或绕过宿主审批策略；不主动暴露明文密钥。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-27"]
    y-axis "stars" 99 --> 103
    line [101, 100, 101, 100, 101, 100, 102, 102]
```

2026-11-28 101 → 2026-12-27 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2df8bd0bc0cb` · [字段定义](../../DATASET.md)*
