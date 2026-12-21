# wjxcom/wjx-ai-kit

⭐ 26 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/wjxcom/wjx-ai-kit) · [官网](https://www.npmjs.com/package/wjx-mcp-server) · 组织维护 · 中文 README

**面向 AI Agent 与开发者的问卷星 OpenAPI 全栈工具包**

围绕问卷星 OpenAPI 的三层工具包：TypeScript SDK 提供共享业务基础层，CLI 作为默认主入口（不要求客户端支持 MCP，覆盖初始化、诊断、profile、Skill 安装等），MCP Server 处于 secondary/maintenance-mode 定位，仅覆盖核心业务子集。支持通过 Survey JSON（JSONL）创建和修改问卷，服务端将其转换为 XML 原生逻辑，并提供答卷查询与报告命令。API Key 从问卷星后台获取，支持私有化部署的 --base-url 配置。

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

- SDK + CLI + MCP Server 三层结构，CLI 为默认入口
- Survey JSON（JSONL）统一问卷创建与修改，服务端转 XML 逻辑
- 支持 AI 助手自动完成安装与连接验收的引导流程
- 私有化部署可通过 --base-url 指定域名

## 适用场景

- 让 AI Agent 或自动化脚本调用问卷星 API 创建和分析问卷
- 在 Claude Desktop、Cursor 等 MCP 客户端中接入问卷星
- Node.js/TypeScript 程序中程序化集成问卷星 OpenAPI
- 终端/CI 环境下批量管理问卷与答卷数据

## 场景标签

 · 领域:调查问卷/API 开发工具

## 证据(README 行号)

> L3: 问卷星官方开源 AI 工具包：SDK 提供共享业务基础层，CLI 是完整的主入口，MCP Server 提供面向原生 MCP 客户端的核心业务子集。
> L15: CLI 是默认入口：它不要求客户端支持 MCP，适合 AI Agent、自动化脚本和人工终端操作。MCP 处于 secondary / maintenance-mode 定位，只覆盖核心业务子集；初始化、诊断、profile、补全

## 星数曲线

```mermaid
xychart-beta
    title "wjxcom/wjx-ai-kit 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 23 --> 27
    line [24, 26, 26]
```

2026-11-22 24 → 2026-12-21 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `02771e9ad879` · [字段定义](../../DATASET.md)*
