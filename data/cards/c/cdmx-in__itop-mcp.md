# cdmx-in/itop-mcp

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cdmx-in/itop-mcp) · [官网](https://cdmx.in) · 个人维护

**让 AI 助手用自然语言查询 iTop ITSM 的 MCP 服务器**

面向 iTop ITSM 的 Model Context Protocol 服务器：AI 客户端（Claude Desktop、Claude Code、Open WebUI 等）提问后，服务器自动检测对应 iTop 类、构建 OQL 查询并返回可读结果。提供自然语言查询与 REST 操作列举两个工具，内置 12 类专用处理器（工单、变更、服务器、人员、团队等）加通用处理器兜底，支持 SLA 达标分析、分组计数与模糊名称匹配。仅向 iTop 发送 core/get 与 list_operations，保持只读。经 PyPI 分发，支持 stdio 与 Streamable HTTP 传输。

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

- 自然语言查询工具 smart_query_v2，自动检测类、过滤器、分组与计数
- 12 个专用类处理器加通用处理器，覆盖工单/CMDB/人员等 12 类对象
- SLA 与期限分析：breached / on time / closed on time
- 只读设计：仅发送 core/get 与 list_operations，查询值转义后才进入 OQL

## 适用场景

- 用自然语言查询工单、事件与变更记录
- 按组织、状态、位置等维度对 CMDB 资产做分组统计
- 检查工单 SLA 是否逾期或按时关闭
- 通过 Claude Code 一条命令接入 iTop 实例

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: A Model Context Protocol server for iTop ITSM. Your assistant (Claude Desktop, Claude Code, Open WebUI, …) asks a q
> L29: - 🔒 **Read-only**: the server only ever reads from iTop

## 星数曲线

```mermaid
xychart-beta
    title "cdmx-in/itop-mcp 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-23 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ad4266e9c9e9` · [字段定义](../../DATASET.md)*
