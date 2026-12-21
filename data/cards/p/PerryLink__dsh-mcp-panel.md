# PerryLink/dsh-mcp-panel

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**给 DeepSeek Harness MCP client 提供的服务器管理与工具试用控制台**

以 dsh-plugin 形式安装的 MCP 管理控制台，运行在官方 DeepSeek Harness MCP client 之上：通过 /mcp 命令查看各 server 的传输、目标、工具数与连接状态，提供健康诊断、连通性探测与经官方工具管线的工具试用调用；设置页支持 config.servers 的增删改、OAuth 授权管理与凭据引用。写入默认关闭，开启后受 owner-only、一次性 preview token、consent gate、自动备份与 loader 复验约束；传输与协议由官方实现，插件不自己实现。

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

- /mcp 命令提供状态行、health 自愈建议、probe 探测与 call 试用调用
- 插件页提供 manager 条目 CRUD、OAuth 管理与 schema 感知工具试用台
- 写入默认关闭，带 preview token、consent gate、备份与复验机制
- 面板内容不进入模型上下文，敏感值渲染前打码

## 适用场景

- 不用手改 YAML，在设置页增删改 MCP 服务器配置
- 排查 MCP 服务器连接失败原因并获得自愈建议
- 在接入模型前试用 MCP 工具调用并查看结果
- 管理 MCP 服务器的 OAuth 授权与凭据引用

## 场景标签

 · 领域:开发者工具/LLM基础设施

## 证据(README 行号)

> L11: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **插件 → MCP** 里查看实时状态、增删改服务器、管理 OAuth、看健康诊断、试用工具调用。
> L42: 官方 MCP client 是桥接层：每个 MCP 服务器一行 `@deepseek-ai/dsh-mcp-client`（独立行）或官方 manager 的一个 `config.servers` 条目，由它连接传输、同步工具、注
> L92: `dsh-mcp-panel` 是官方 MCP client 之上的体验层：官方 manager 的实时视图、Settings 原生配置写入、旧行可逆 patch 写入，以及 schema 感知的工具试用。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 97 --> 102
    line [99, 98, 99, 100, 101, 100, 101, 100, 101, 100, 100]
```

2026-11-22 99 → 2026-12-21 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ee8e75ff830e` · [字段定义](../../DATASET.md)*
