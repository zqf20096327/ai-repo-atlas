# rumata-estor/modx3-mcp

⭐ 10 · PHP · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rumata-estor/modx3-mcp) · [官网](https://alex-palochkin.com/proektnaya-deyatelnost/modx-ai-agents/) · 组织维护

**给 MODX CMS 接入 AI agent 的 MCP 服务器与组件**

MCP server 与 MODX Revolution 2.8.x/3.x 组件，向 AI agent 提供以 MODX 对象为中心的管理层：199 个服务器动作（198 个公开 MCP 工具）覆盖资源、模板、chunk、snippet、TV、系统设置、用户权限及 MIGX/miniShop2 等 extras。内置依赖图分析、变更前预览与安全备份、写操作加锁、能力组开关与外部审计日志。基于 dampilov94 的原版 modxMCP 演化，采用共享模块化运行时适配 MODX 2/3，MIT 许可，Node.js 端使用 stdio 传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 199 个服务器动作/198 个公开 MCP 工具，覆盖 MODX 资源、元素、设置与权限
- 依赖图分析：元素引用关系、失效引用与未使用元素检测
- 安全机制：变更预览、自动备份、写操作加锁、能力组限制、审计日志
- 管理界面支持 9 种语言，含依赖图可视化面板

## 适用场景

- 让 AI agent 在真实 MODX 站点上做受控的内容与结构变更
- 变更前检查 chunk/TV 等元素的引用与影响范围
- 多 MODX 项目的团队对 agent 操作做权限限制与审计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: **MODX MCP** is an MCP server (**Model Context Protocol**) and component line for **MODX Revolution 2.8.x and 3.x**
> L85: MODX MCP gives the agent a dedicated management layer that works with these things as MODX objects. The agent can:
> L120: The Node.js part of MODX MCP uses the standard `stdio` transport and works with MCP hosts that can start a local M

## 星数曲线

```mermaid
xychart-beta
    title "rumata-estor/modx3-mcp 星数(近 6 点)"
    x-axis ["2026-10-19", "2026-10-29", "2026-11-06", "2026-11-08", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 11
    line [3, 4, 3, 5, 10, 10]
```

2026-10-19 3 → 2026-12-26 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4f83e3dd5c1e` · [字段定义](../../DATASET.md)*
