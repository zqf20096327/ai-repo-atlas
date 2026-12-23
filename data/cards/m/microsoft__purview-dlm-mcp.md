# microsoft/purview-dlm-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/purview-dlm-mcp) · 组织维护

**给管理员用 AI 助手诊断 Purview 数据生命周期管理问题**

面向 Microsoft Purview 数据生命周期管理（DLM）的 MCP 诊断服务器，通过 Exchange Online 与 Security & Compliance PowerShell 会话执行只读命令。提供 5 个 MCP 工具（只读 PowerShell 执行、执行日志、Microsoft Learn 文档查询、GitHub 报障、反馈提交）、11 份 TSG 排障指南和 72 项自动诊断检查。命令经只读 cmdlet 白名单校验，采用 MSAL 交互式登录，不存储凭据。需 Node.js 18+、PowerShell 7 与具备双工作负载读权限的管理员账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP 工具与 11 份 TSG 排障指南
- 72 项诊断检查自动解析 PowerShell 输出并给出修复建议
- 只读 cmdlet 白名单，变更类命令被阻止
- MSAL 交互式浏览器登录，不持久化凭据

## 适用场景

- 排查保留策略不生效或卡在错误状态的问题
- 诊断归档邮箱不移动、辅助归档未创建等故障
- 让 Claude Desktop 或 VS Code 中的 AI 助手按 TSG 流程逐步排查

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: An MCP (Model Context Protocol) server for diagnosing Microsoft Purview Data Lifecycle Management issues via Exchang
> L11: - **5 MCP tools** — `run_powershell` for executing read-only Exchange Online commands, `get_execution_log` for retr

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/purview-dlm-mcp 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f7bd322ee331` · [字段定义](../../DATASET.md)*
