# PerryLink/dsh-mcp-panel

⭐ 102 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**DSH 宿主的 MCP 服务器管理与诊断控制台插件**

运行在 DeepSeek Harness（DSH）Web GUI 上的社区插件，把 MCP 服务器的增删改查与工具试用收进一个设置页：读取官方 `ctx.mcpManager` 实时状态、经官方 Settings 编辑 `config.servers`、管理 OAuth 授权，并提供 `/mcp` 命令做健康诊断与连通性探测。写入默认关闭（`writeEnabled: false`），开启后每次写入保留备份、loader 复验并在失败时回滚；面板与试用结果不进入模型上下文。依赖 DSH >=0.3.0-rc.4 与 Node >=24.9，经 `dsh plugin` 命令安装。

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

- `/mcp` 系列命令：状态摘要、health 自愈建议、probe 探测、隔离工具试用
- 对 `config.servers` 的 Settings CRUD，写入需审批且自动备份可回滚
- 凭据引用 `${credential:REF}` 与 OAuth 一键授权/退出，密钥渲染前打码
- 内置社区 MCP server 推荐目录与配置导入导出

## 适用场景

- 在 DSH Web GUI 中集中查看各 MCP server 的连接健康与重连状态
- 通过表单而非手改 YAML 来增删改 MCP 服务器配置
- 在不污染模型上下文的前提下试用 MCP 工具调用
- 排查 MCP 连接故障（ENOENT、超时、401/403、DNS 等）

## 场景标签

 · 领域:LLM 生态/开发运维工具

## 证据(README 行号)

> L10: *MCP management console for DeepSeek Harness: live manager status, Settings-backed config.servers CRUD, OAuth actio
> L24: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 
> L131: - **不适用边界（Non-goals）**：不取代官方 MCP client/manager 传输与协议实现；不包装工具注册表或绕过宿主审批策略；不主动暴露明文密钥。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 98 --> 103
    line [99, 100, 101, 100, 101, 100, 101, 100, 102, 102]
```

2026-11-26 99 → 2026-12-25 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d50c4d66071d` · [字段定义](../../DATASET.md)*
