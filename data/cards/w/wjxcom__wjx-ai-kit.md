# wjxcom/wjx-ai-kit

⭐ 26 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/wjxcom/wjx-ai-kit) · [官网](https://www.npmjs.com/package/wjx-mcp-server) · 组织维护 · 中文 README

**给 AI Agent 和开发者的问卷星 OpenAPI 工具包（SDK/CLI/MCP）**

问卷星官方开源的 OpenAPI 全栈工具包，由三层组成：TypeScript SDK 提供共享业务基础层，CLI 为默认主入口（不要求客户端支持 MCP，覆盖初始化、诊断、问卷创建、响应查询等完整能力），MCP Server 处于 secondary/maintenance-mode 定位，仅提供核心业务子集，部分功能保持 CLI-only。支持 AgentToken 与 ApiKey 两种凭据配置方式，提供问卷模板生成、--dry-run 预检、离线命令参考等机制。安装依赖 Node.js/npm 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层结构：SDK 共享基础层 + CLI 完整主入口 + MCP Server 核心子集
- CLI 为默认入口，不要求客户端支持 MCP
- 支持 AgentToken/ApiKey 双凭据配置与环境变量 WJX_TOKEN
- 提供 --dry-run 预检、离线命令参考与 JSONL 问卷模板生成

## 适用场景

- 在终端或 CI 脚本中自动创建问卷和拉取答卷数据
- 让 AI Agent 通过 AgentToken 直接操作问卷星
- 在 Claude Desktop/Cursor 等 MCP 客户端中调用问卷星核心功能
- 在 Node.js/TypeScript 程序中集成问卷星 OpenAPI

## 场景标签

 · 领域:开发者工具/API 集成

## 证据(README 行号)

> L3: 问卷星官方开源 AI 工具包：SDK 提供共享业务基础层，CLI 是完整的主入口，MCP Server 提供面向原生 MCP 客户端的核心业务子集。
> L16: CLI 是默认入口：它不要求客户端支持 MCP，适合 AI Agent、自动化脚本和人工终端操作。MCP 处于 secondary / maintenance-mode 定位，只覆盖核心业务子集；初始化、诊断、profile、补全

## 星数曲线

```mermaid
xychart-beta
    title "wjxcom/wjx-ai-kit 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 23 --> 27
    line [24, 26, 26]
```

2026-11-27 24 → 2026-12-26 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf4b2185dbfc` · [字段定义](../../DATASET.md)*
