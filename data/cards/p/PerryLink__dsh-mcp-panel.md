# PerryLink/dsh-mcp-panel

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**DeepSeek Harness 的 MCP 服务器管理控制台插件**

以 dsh 插件形式安装的 MCP 管理控制台，运行在官方 DeepSeek Harness MCP client 之上。提供 /mcp 命令查看每个服务器的传输方式、连接状态、工具数与最近错误，支持健康诊断、连通性探测与经官方工具管线的试用调用；设置页可对服务器做增删改（走官方 Settings 或带备份与回滚的 patch 写入，默认关闭）、管理 OAuth、浏览 Resources 与试用工具。面板内容不进入模型上下文，连接状态未观测时如实显示 unknown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /mcp 命令集：状态、工具清单、健康诊断、probe、restart 与试用调用
- manager 条目经官方 Settings 写入，旧 client 行写入默认关闭并有备份与失败回滚
- 工具试用台走官方 ctx.tools.execute() 管线，权限与审批全程生效
- UI 支持 8 种语言，/mcp 输出支持 en/zh/es/pt/hi

## 适用场景

- 在不手改 YAML 的情况下管理 DSH profile 里的 MCP 服务器
- 排查 MCP 服务器连接失败并按健康诊断建议自愈
- 在接入模型前试用 MCP 工具调用并查看 schema 与结果
- 集中查看 MCP 服务器 OAuth 授权与凭据引用状态

## 场景标签

 · 领域:LLM 基础设施/MCP 管理

## 证据(README 行号)

> L11: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **插件 → MCP** 里查看实时状态、增删改服务器、管理 OAuth、看健康诊断、试用工具调用。
> L42: 官方 MCP client 是桥接层：每个 MCP 服务器一行 `@deepseek-ai/dsh-mcp-client`（独立行）或官方 manager 的一个 `config.servers` 条目，由它连接传输、同步工具、注
> L92: `dsh-mcp-panel` 是官方 MCP client 之上的体验层：官方 manager 的实时视图、Settings 原生配置写入、旧行可逆 patch 写入，以及 schema 感知的工具试用。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 95 --> 102
    line [96, 98, 99, 98, 99, 100, 101, 100, 101, 100, 101, 100, 100]
```

2026-11-20 96 → 2026-12-19 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d5b375aab508` · [字段定义](../../DATASET.md)*
