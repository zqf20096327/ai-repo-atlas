# wjxcom/wjx-ai-kit

⭐ 26 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wjxcom/wjx-ai-kit) · [官网](https://www.npmjs.com/package/wjx-mcp-server) · 组织维护 · 中文 README

**问卷星 OpenAPI 的开发者工具包：SDK+CLI+MCP**

问卷星官方开源的全栈工具包，包含三部分：TypeScript SDK 提供共享业务基础层，CLI 为默认主入口（不要求客户端支持 MCP，面向 AI Agent、自动化脚本与终端操作），MCP Server 为 MCP 客户端提供核心业务子集。功能覆盖问卷创建、回答查询与报告输出，凭据通过 AgentToken 或 ApiKey 配置，区分企业版、专业版与免费版权限。安装后命令名为 wjx，当前源码版本 0.4.9，npm 源尚未提供该版本时需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三组件结构：SDK 共享基础层 + CLI 主入口 + MCP Server 核心子集
- CLI 不依赖 MCP 客户端支持，可直接在终端、脚本与 CI 中运行
- 提供一段可直接发给 AI 助手的自动安装配置提示词
- 支持 AgentToken 与 ApiKey 双凭据，含同企业校验与 WJX_TOKEN 环境变量

## 适用场景

- 在终端或 CI 脚本中批量创建问卷和拉取回答数据
- 在 Claude Desktop、Cursor 等 MCP 客户端中接入问卷星
- 让 AI Agent 通过 CLI 自动完成问卷创建与分析流程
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
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 23 --> 27
    line [24, 26, 26]
```

2026-11-28 24 → 2026-12-27 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e955f91e180` · [字段定义](../../DATASET.md)*
