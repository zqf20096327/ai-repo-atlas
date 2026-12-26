# KamiSama-97/centrex-genesys-cloud-mcp-server

⭐ 6 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/KamiSama-97/centrex-genesys-cloud-mcp-server) · [官网](https://goateddev.com/centrex/) · 组织维护

**给 AI 助手接入 Genesys Cloud 的 MCP 服务器**

Centrex 是面向 Genesys Cloud™ 的 MCP 服务器，让 Claude、GitHub Copilot 等 AI 助手读取并安全变更用户的组织。通过 search/describe/execute/plan/apply/status 六个动作访问 Platform API（目录含 3,301 个操作），读取直接执行，写入须先出计划、经人工批准后 apply。提供命令行（centrex）与 MCP 服务器（centrex mcp）两种形态，npm 分发，源码不公开，采用专有许可但可免费安装使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个动作封装 Genesys Cloud Platform API，目录含 3,301 个操作
- 写入必须经 plan→人工批准→apply 流程，过期/失效计划被拒
- 只读模式 CENTREX_READ_ONLY=1、密钥脱敏、写入记录到 apply-log.jsonl
- 一个 npm 包同时提供 CLI 与 MCP 服务器

## 适用场景

- 用自然语言排查 Genesys Cloud 呼叫未被接听的原因
- 让 Claude 审查 Architect 流程并指出问题
- 通过对话查询用户角色、队列成员等组织信息
- 按审批计划安全地变更组织配置（如创建队列、赋技能）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: Centrex is an MCP server (Model Context Protocol) for Genesys Cloud™. It lets Claude, GitHub Copilot and other
> L35: It is a command (`centrex`) and an MCP server (`centrex mcp`) in one npm package:
> L109: Centrex signs in with an OAuth client of your org (Client Credentials grant). The agent can do only what the

## 星数曲线

```mermaid
xychart-beta
    title "KamiSama-97/centrex-genesys-cloud-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-24 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4c326381a8f` · [字段定义](../../DATASET.md)*
