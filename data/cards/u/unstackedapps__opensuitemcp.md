# unstackedapps/opensuitemcp

⭐ 35 · TypeScript · NOASSERTION · 推送 2026-10-27 · [GitHub](https://github.com/unstackedapps/opensuitemcp) · [官网](https://opensuitemcp.com) · 组织维护

**NetSuite ERP 的 MCP 客户端：让 AI 模型连接企业业务数据**

Source-available 的 NetSuite MCP 客户端，提供聊天 UI 接入 NetSuite AI Connector Service 与 MCP Standard Tools，可在对话中运行 SuiteQL、记录、报表与保存的搜索。支持 BYO LLM key（Gemini/Claude/OpenAI 或 OpenAI 兼容端点）、Personas 角色系统、四种来源的技能包管理（Oracle/Community/Connected/Custom）、Companion 提示词库；也可作为 MCP server 供外部 agent 以用户身份操作工作区。支持单命令服务器安装与 AWS 部署，自托管供内部使用，商业权利归 Unstacked Apps。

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

- 通过 NetSuite AI Connector + MCP Standard Tools 在聊天中运行 SuiteQL、记录、报表与保存的搜索
- 可同时作为 MCP server，外部 agent 经 OAuth 2.1 或 Bearer 认证以用户权限操作
- 四种技能来源（Oracle/Community/Connected/Custom）与 Auto/Slash command/Disabled 三种调用模式
- 支持 pnpm bootstrap:aws 一键在 AWS 部署与一键销毁

## 适用场景

- 让团队通过对话查询和操作 NetSuite 业务数据
- 为不同岗位配置专属 Persona 与配套技能
- 把外部 AI agent 接入企业 NetSuite 工作区
- 在 AWS 或自有 Linux 服务器上自托管部署

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Source-available **NetSuite MCP client** — chat UI for NetSuite’s AI Connector Service, MCP Standard Tools, Companio
> L9: Bring your own LLM keys (**Google Gemini**, **Anthropic Claude**, **OpenAI**, or an **OpenAI-compatible** endpoint).
> L102: OpenSuiteMCP can also be an **MCP server**, so an external AI agent works

## 星数曲线

```mermaid
xychart-beta
    title "unstackedapps/opensuitemcp 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-09"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-10 31 → 2026-12-09 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9dfd9b14a4e0` · [字段定义](../../DATASET.md)*
