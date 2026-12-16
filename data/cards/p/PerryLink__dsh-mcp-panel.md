# PerryLink/dsh-mcp-panel

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**为 DeepSeek Harness MCP 客户端提供可视化服务器管理与工具试用面板**

运行于 DeepSeek Harness 之上的 dsh-plugin 社区插件，在官方 MCP client 桥接层之上提供管理控制台：通过 /mcp 命令查看各 MCP 服务器的传输方式、工具数、连接状态与健康诊断，试用工具调用；设置页提供服务器增删改表单，写入以只追加 cordis.patch.yml 片段落地，经审批、自动备份与 loader 复验。面板只读运行时状态，不接触传输、OAuth 与协议；依赖官方 dsh 宿主（engines.dsh 版本约束）与 Node 22.19+/24.9+。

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

- /mcp 命令族：状态行、工具列表、健康诊断、连通性探测与工具试用调用
- Server CRUD 经审批写入 cordis.patch.yml，自动备份并在报成功前对照 loader 复验
- 面板内容不进入模型上下文，URL/header/token 渲染前打码
- 内置社区 MCP 服务器目录，支持一键添加与配置导入/导出

## 适用场景

- 为 DeepSeek Harness 管理多个 MCP 服务器的增删改，避免手改 YAML
- 在接入 MCP 服务器后查看连接状态并排查故障
- 通过试用台在不进入模型上下文的前提下试调用 MCP 工具

## 场景标签

 · 领域:LLM 基础设施/MCP 生态

## 证据(README 行号)

> L9: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **设置 → 插件 → MCP** 里增删改服务器、看健康诊断、试用工具调用。
> L40: 官方 MCP client 是桥接层：每个 MCP 服务器一行 `@deepseek-ai/dsh-mcp-client`，由它连接传输、同步工具、注册 `mcp__<server>__<tool>`。`dsh-mcp-panel
> L148: `@deepseek-ai/dsh-mcp-client` 是**唯一的桥接层**：每个 MCP server 一个插件实例，以手写 `cordis.yml` 行的形式配置，负责连接传输、同步工具并注册 `mcp__<serve

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 93 --> 102
    line [94, 95, 96, 98, 99, 98, 99, 100, 101, 100, 101, 100, 101, 101]
```

2026-11-17 94 → 2026-12-16 101（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `48f582d37f58` · [字段定义](../../DATASET.md)*
