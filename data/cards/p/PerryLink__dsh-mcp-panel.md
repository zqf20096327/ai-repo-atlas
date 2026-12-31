# PerryLink/dsh-mcp-panel

⭐ 103 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**DSH 官方 MCP 客户端的管理控制台插件**

构建在官方 @deepseek-ai/dsh-mcp-manager 与 dsh-mcp-client 之上的 MCP 管理控制台：提供 /mcp 命令查看实时连接状态、派生自愈诊断建议，设置页对 config.servers 做增删改（写入默认关闭、经审批与自动备份），并经官方 ctx.tools.execute() 管线提供隔离的工具试用台。面向使用 DeepSeek Harness Web GUI 的用户集中观测与管理 MCP 服务器；不取代官方传输与协议实现，面板内容不注入模型上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /mcp 命令族：状态摘要、health 自愈建议、probe 连通性探测与工具试用调用
- config.servers CRUD 走官方 Settings，支持 revision 冲突检测、自动备份与失败回滚
- 写入默认关闭，运行 agent 时强制走宿主审批链，试用结果不进入模型上下文
- OAuth 授权管理与 ${credential:REF} 凭据引用，渲染前统一脱敏

## 适用场景

- 在 DSH Web GUI 集中观测 MCP 服务器的连接健康与重连状态
- 通过表单安全地增删改 MCP 服务器配置并管理 OAuth
- 在不污染模型上下文的前提下试用已接入的 MCP 工具
- 排查 MCP 连接故障并获取诊断建议

## 场景标签

 · 领域:AI 基础设施/MCP 管理

## 证据(README 行号)

> L10: *MCP management console for DeepSeek Harness: live manager status, Settings-backed config.servers CRUD, OAuth actio
> L28: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 
> L61: |**模型与上下文**|不注册常驻模型工具、不注入系统提示词；Resources 浏览与工具试用结果仅面板可见，永不进入模型上下文|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 99 --> 104
    line [101, 100, 101, 100, 101, 100, 102, 103, 103]
```

2026-12-01 101 → 2026-12-31 103（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1ad87d7fd82d` · [字段定义](../../DATASET.md)*
