# PerryLink/dsh-mcp-panel

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**DeepSeek Harness 官方 MCP client 的管理控制台插件**

运行在 DSH Web GUI 中的 dsh-plugin 插件，为官方 DeepSeek Harness MCP client/manager 提供管理面板：在 插件→MCP 页查看各 server 的 transport、连接状态、工具数、OAuth 与错误诊断，经官方 Settings 做 config.servers 的增删改（写入默认关闭，含审批、token 绑定、备份与失败回滚），并提供 /mcp 命令与 schema 感知的工具试用台。传输与协议仍由官方实现，本插件只操作官方配置与状态面。安装需已有 DSH 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /mcp 命令族：状态、tools、health 自愈建议、probe 探测、经官方工具管线的试用调用
- manager 条目走官方 Settings 的 config.servers 原生 CRUD，旧 client 行走可逆 patch 写入
- 所有写入默认关闭，显式开启后仍受 owner-only、preview token、consent gate、备份与复验约束
- 面板内容不进入模型上下文；/mcp 输出支持 en/zh/es/pt/hi 五种语言

## 适用场景

- 不手改 YAML，在图形面板里增删改和排查 MCP 服务器
- 试用某个 MCP server 的工具调用并查看输出 schema
- 诊断 MCP 连接失败原因并获取自愈建议

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **插件 → MCP** 里查看实时状态、增删改服务器、管理 OAuth、看健康诊断、试用工具调用。
> L92: `dsh-mcp-panel` 是官方 MCP client 之上的体验层：官方 manager 的实时视图、Settings 原生配置写入、旧行可逆 patch 写入，以及 schema 感知的工具试用。
> L158: `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（独立行/旧 profile）是**唯一的桥接层**：manager 持有

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 94 --> 102
    line [95, 96, 98, 99, 98, 99, 100, 101, 100, 101, 100, 101, 101]
```

2026-11-18 95 → 2026-12-17 101（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f91d0df2ce1d` · [字段定义](../../DATASET.md)*
