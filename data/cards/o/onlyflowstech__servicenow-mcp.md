# onlyflowstech/servicenow-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/onlyflowstech/servicenow-mcp) · [官网](https://onlyflows.tech) · 组织维护

**给 AI 客户端接入 ServiceNow 实例的 MCP 服务器**

一个以 stdio 通信的 ServiceNow MCP 服务器，让 Claude Code、Cursor 等 MCP 客户端按配置的权限读取和修改 ServiceNow 记录。提供表/字段白名单（默认拒绝）、破坏性操作确认标志、批量操作默认 dry run 与上限、stderr 活动事件等治理机制；凭据在本机隐藏提示输入并加密存储在 ~/.servicenow-mcp，不写入客户端配置。通过 npm 全局安装，附带向导式 setup 工具完成连接配置与客户端注册。README 说明其控制不能防御拥有 shell 权限的客户端。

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

- 按 profile 配置表与字段读写白名单，默认拒绝全部访问
- sn_delete/sn_batch 需 confirm:true，批量默认 dry run、单次上限 10,000 条记录
- 凭据隐藏提示输入、加密存储于 owner-only 目录，不进入客户端配置
- servicenow-mcp-setup 向导完成凭据校验、授权与客户端自动注册

## 适用场景

- 在 Claude Code/Cursor 中用自然语言查询和汇总 ServiceNow 工单
- 以最小权限白名单让 AI 助手安全地操作 CMDB/ITSM 记录
- 通过脚本化 setup 在 CI 中预配置 ServiceNow 连接 profile

## 场景标签

 · 领域:IT 服务管理/AI 工具集成

## 证据(README 行号)

> L3: A governed ServiceNow MCP server: it lets an AI client read and change records on your instances, within limits you 
> L12: The server exposes 26 tools over stdio. Every call runs inside controls that
> L58: (see Connecting a client). Requires Node.js 20 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "onlyflowstech/servicenow-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5cc7863840c4` · [字段定义](../../DATASET.md)*
