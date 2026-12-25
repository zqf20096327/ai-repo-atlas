# yzonur/sap-adt-mcp

⭐ 22 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yzonur/sap-adt-mcp) · [官网](https://github.com/yzonur/claude-for-abap) · 个人维护

**让 Claude 通过 MCP 实时读写 SAP 系统的 ADT 服务器**

一个 Node.js 实现的 MCP 服务器，通过 SAP 的 ADT HTTP API（NetWeaver/S4 自带，无需在 SAP 侧安装组件）为 Claude 及其他 MCP 客户端提供 50+ 工具：读取/编辑/激活 ABAP 源码、语法检查、单元测试、ATC、跨系统 diff、传输管理、调试器操作等。支持多系统配置、readOnly 写保护、写操作 JSONL 审计日志、读结果 60 秒缓存，以及默认开启的可关闭的红acted 错误上报。需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 封装 ADT 端点的工具，覆盖源码 CRUD、质量检查、传输、调试等 12 类
- 多系统配置：一台服务器连 DEV/QAS/PRD，支持跨系统源码与传输 diff
- readOnly 模式与写操作 JSONL 审计日志，记录 AI 的每次修改
- 只读工具结果 60 秒内存缓存，写操作自动失效缓存

## 适用场景

- 在聊天窗口里让 AI 读取、检索并修改 ABAP 源码
- 让 agent 跨 DEV/QAS/PRD 对比同一对象的差异
- 用 AI 跑语法检查、单元测试和 ATC 并解读结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **MCP server giving Claude (and any MCP-compatible client) live access to SAP systems via ADT.**
> L21: system. This server speaks ADT on behalf of the agent so the agent can do real
> L224: ### Claude Code (CLI)

## 星数曲线

```mermaid
xychart-beta
    title "yzonur/sap-adt-mcp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0bd57f3db1f1` · [字段定义](../../DATASET.md)*
