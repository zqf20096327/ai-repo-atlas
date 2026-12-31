# PerryLink/dsh-mcp-panel

⭐ 103 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 组织维护 · 中文 README

**给 DeepSeek Harness 用户的 MCP 服务器管理控制台插件**

运行于 DSH Web GUI 的社区插件，构建在官方 dsh-mcp-manager/client 之上，提供面向人眼的 MCP 控制台：/mcp 命令输出状态摘要、健康诊断与自愈建议、连通性探测与工具试用调用；设置页支持对 config.servers 的增删改启停、OAuth 授权管理与配置导入导出。写入默认关闭且带审批、备份与回滚机制，试用结果不进入模型上下文。需要宿主 DSH 0.4.x 与 Node 24/26，经 dsh plugin 命令安装。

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

- /mcp 命令族：状态摘要、health 自愈建议、probe 探测、隔离工具试用
- Settings 表单 CRUD，写入带 revision 冲突检测、自动备份与失败回滚
- 密钥经宿主 credentials 服务以 ${credential:REF} 引用，渲染前脱敏
- 内置社区 MCP server 推荐目录与配置导入导出

## 适用场景

- 在 DSH Web GUI 集中查看各 MCP 服务器连接状态与故障原因
- 用表单代替手改 cordis.yml 来增删改 MCP 服务器配置
- 在隔离试用台里调试 MCP 工具调用而不污染模型上下文
- 管理 MCP 服务器的 OAuth 授权与凭据引用

## 场景标签

 · 领域:开发者工具/MCP 管理

## 证据(README 行号)

> L9: **把 MCP 服务器的增删改和工具试用收进一个设置页——状态诚实、写入可逆。**
> L28: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 
> L135: - **不适用边界（Non-goals）**：不取代官方 MCP client/manager 传输与协议实现；不包装工具注册表或绕过宿主审批策略；不主动暴露明文密钥。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2eba402e8597` · [字段定义](../../DATASET.md)*
