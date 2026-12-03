# PerryLink/dsh-mcp-panel

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**DeepSeek Harness 的 MCP 服务器管理控制台插件**

架在官方 @deepseek-ai/dsh-mcp-client 之上的管理控制台：/mcp 命令提供每 server 的 transport、工具数、连接状态、健康诊断与经官方工具管线的试用调用；设置页提供 server 增删改表单，操作渲染为只追加的 cordis.patch.yml 片段，写入走审批、自动备份并对照 loader 复验。传输、OAuth 与协议不改动；面板内容不进入模型上下文。经 dsh plugin 命令安装，需 Node ^22.19.0 || >=24.9.0 与 DeepSeek Harness 0.2.x 宿主。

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

- /mcp 命令：健康诊断、工具列表、连通性探测与试用调用
- server CRUD 以只追加 patch 片段落地，走审批并自动备份
- 每次写入对照 loader 重放状态复验，失败如实上报
- 内置社区 MCP server 目录，支持目录项一键添加

## 适用场景

- 不改 YAML 地增删改 DeepSeek Harness 里的 MCP 服务器
- 排查 MCP 服务器连接错误并获得自愈建议
- 在面板中试用 MCP 工具调用而不进入模型上下文

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L9: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **设置 → 插件 → MCP** 里增删改服务器、看健康诊断、试用工具调用。
> L40: 官方 MCP client 是桥接层：每个 MCP 服务器一行 `@deepseek-ai/dsh-mcp-client`，由它连接传输、同步工具、注册 `mcp__<server>__<tool>`。`dsh-mcp-panel
> L88: `dsh-mcp-panel` 是官方 MCP client 之上的体验层：只读运行时视图加上安全可逆的 profile 写入。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03"]
    y-axis "stars" 88 --> 102
    line [91, 89, 93, 94, 95, 96, 98, 99, 98, 99, 100, 101, 101]
```

2026-10-31 91 → 2026-12-03 101（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6eb82807f9a4` · [字段定义](../../DATASET.md)*
