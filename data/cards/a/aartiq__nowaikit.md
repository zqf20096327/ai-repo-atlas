# aartiq/nowaikit

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aartiq/nowaikit) · [官网](https://nowaikit.com) · 个人维护

**把 Claude/ChatGPT 等 AI 客户端接入 ServiceNow 的 MCP 服务器**

面向 ServiceNow 平台的 MCP 服务器，提供覆盖 ITSM、ITOM、CMDB、HRSD、CSM、Flow Designer、脚本与门户的 500+ 工具，默认只读，写操作需按权限分级（WRITE_ENABLED/CMDB_WRITE_ENABLED/SCRIPTING_ENABLED）显式开启，并写入审计日志。通过 npm 全局安装，向导式配置生成 MCP 客户端配置文件，支持 stdio 与 HTTP 两种运行方式，提供 nowaikit doctor 诊断、search_tools 按需发现工具以控制 token 开销，并经 A2A 与 ServiceNow 自带 AI agent 交互。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500+ ServiceNow 工具，覆盖 ITSM/ITOM/CMDB/HRSD/CSM/Flow Designer
- 默认只读，写操作按权限分级开启并记录审计日志
- 工具按需发现（search_tools/lean 模式）与角色包控制上下文体积
- 支持 stdio/HTTP 运行、A2A 协议与 MCP Skills 扩展

## 适用场景

- 用自然语言查询和处理 ServiceNow 工单、变更与 CMDB 记录
- 在 Claude Desktop/Cursor 等 MCP 客户端中管理多个 ServiceNow 实例
- 运维团队按角色开放有限的写权限与审计追踪

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Connect Claude, ChatGPT, Gemini, Cursor, Copilot, or any AI, to ServiceNow.**
> L13: 500+ tools across ITSM, ITOM, CMDB, HRSD, CSM, Flow Designer, scripting & portal. Read, build, query and automate a

## 星数曲线

```mermaid
xychart-beta
    title "aartiq/nowaikit 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-11-26 18 → 2026-12-25 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1b697453c75e` · [字段定义](../../DATASET.md)*
