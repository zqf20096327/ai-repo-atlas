# PerryLink/dsh-mcp-panel

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**给 DeepSeek Harness 用户的 MCP 服务器管理控制台**

以 dsh 插件形式安装到 DeepSeek Harness（官方 MCP client）之上的管理面板：提供 /mcp 命令查看每个 MCP 服务器的传输方式、工具数、连接状态与错误，派生自愈建议；设置页提供服务器增删改表单，写入渲染为只追加的 cordis.patch.yml 片段，走审批、自动备份并在写入后对照 loader 复验；另含工具试用台与 Resources 只读浏览。运行要求 Node ^22.19.0 ||>=24.9.0，宿主为 DeepSeek Harness >=0.2.1。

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

- /mcp 命令输出每个 server 的 transport、目标、工具数、连接状态与重连计数
- server CRUD 写入为只追加 patch 片段，走审批、自动备份并复验
- 工具试用台经官方 ctx.tools.execute() 管线调用，权限与审批全程生效
- 输出支持 en/zh/es/pt/hi 五种语言

## 适用场景

- 不手改 YAML，用表单增删改 DeepSeek Harness 的 MCP 服务器配置
- 排查某个 MCP 服务器连接失败的原因并获取自愈建议
- 在面板里试用某个 MCP 工具的调用而不进入模型上下文

## 场景标签

 · 领域:AI 开发工具/MCP 管理

## 证据(README 行号)

> L9: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **设置 → 插件 → MCP** 里增删改服务器、看健康诊断、试用工具调用。
> L88: `dsh-mcp-panel` 是官方 MCP client 之上的体验层：只读运行时视图加上安全可逆的 profile 写入。
> L258: |宿主|DeepSeek Harness `dsh-v0.2.2-rc.4`（2026-11-18 验证）：`engines.dsh >=0.2.1-0 <0.3.0 \|\|>=0.2.2-0 <0.3.0`；P0 兼容路径已

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 88 --> 102
    line [89, 93, 94, 95, 96, 98, 99, 98, 99, 100, 101, 100, 100]
```

2026-11-06 89 → 2026-12-06 100（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `07d50c4d30b5` · [字段定义](../../DATASET.md)*
