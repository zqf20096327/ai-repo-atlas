# PerryLink/dsh-mcp-panel

⭐ 102 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**DeepSeek Harness 用户的 MCP 服务器管理控制台**

运行于 DeepSeek Harness（DSH）Web GUI 的社区插件，构建在官方 dsh-mcp-manager/client 之上，提供 MCP 连接状态的实时观测、健康诊断与自愈建议、config.servers 的增删改（默认关闭写入、审批门控、自动备份与回滚）、OAuth 授权管理，以及经官方工具管线的隔离试用台，试用结果不进入模型上下文。通过 /mcp 命令或插件页操作，支持 5 种输出语言。要求 DSH 0.4.0-alpha.x 与 Node 24.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /mcp 命令提供健康诊断、连通探测与工具试用调用
- Settings 表单管理 config.servers，写入默认关闭并自动备份/回滚
- 工具试用与 Resources 浏览结果不注入模型上下文，密钥渲染前打码

## 适用场景

- 在 DSH 中集中查看 MCP 服务器连接状态与故障原因
- 通过表单安全增删改 MCP 服务器配置而不手改 YAML
- 隔离试用 MCP 工具而不消耗模型上下文

## 场景标签

 · 领域:AI 开发者工具/MCP 管理

## 证据(README 行号)

> L9: **把 MCP 服务器的增删改和工具试用收进一个设置页——状态诚实、写入可逆。**
> L10: *MCP management console for DeepSeek Harness: live manager status, Settings-backed config.servers CRUD, OAuth actio
> L24: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 99 --> 103
    line [100, 101, 100, 101, 100, 101, 100, 102, 102]
```

2026-11-27 100 → 2026-12-26 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e8696a36c641` · [字段定义](../../DATASET.md)*
