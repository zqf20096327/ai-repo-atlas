# aartiq/servicenow-mcp

⭐ 348 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/aartiq/servicenow-mcp) · [官网](https://nowaikit.com) · 组织维护

**把 Claude/ChatGPT 等 AI 客户端接入 ServiceNow 的 MCP 服务器**

NowAIKit 是面向 ServiceNow 实例的 MCP 服务器，提供 500+ 覆盖 ITSM、ITOM、CMDB、HRSD、CSM、Flow Designer、脚本与门户的工具，默认只读，写入、CMDB 写入与脚本执行需分别开启权限开关。通过 search_tools 按需发现工具、角色包与 lean 模式控制上下文体积。支持 stdio 与 HTTP 两种运行方式，提供 nowaikit setup 向导、doctor 诊断、per-user OAuth 登录与本地 web 仪表盘。要求 Node.js 20+，许可为 Source Available。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500+ ServiceNow 工具，默认只读，写入/CMDB/脚本按权限分层开启
- search_tools 按需发现工具与角色包，控制 token 消耗
- stdio 与 HTTP 两种运行模式，支持多实例与 A2A
- nowaikit setup/doctor/update 提供安装向导、诊断与自更新

## 适用场景

- 在 Claude Desktop/Cursor 里用自然语言查询和操作 ServiceNow 工单与 CMDB
- IT 管理员以只读模式安全接入企业 ServiceNow 实例，再按需放开写入权限
- 通过 MCP/A2A 与 ServiceNow 自带 MCP 服务器和 AI agent 协作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: 500+ tools across ITSM, ITOM, CMDB, HRSD, CSM, Flow Designer, scripting & portal. Read, build, query and automate a
> L61: - **`nowaikit doctor`** checks Node, your version, instance reachability (including hibernating PDIs), login, roles
> L75: npm install -g nowaikit

## 星数曲线

```mermaid
xychart-beta
    title "aartiq/servicenow-mcp 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 218 --> 359
    line [229, 230, 231, 232, 233, 234, 329, 343, 344, 347, 348]
```

2026-11-22 229 → 2026-12-21 348（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `56a763acb54a` · [字段定义](../../DATASET.md)*
