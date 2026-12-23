# KamiSama-97/centrex-docs

⭐ 6 · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/KamiSama-97/centrex-docs) · [官网](https://goateddev.com/centrex/) · 组织维护

**给客服中心管理员用的 Genesys Cloud MCP 服务器，AI 安全读写组织**

Centrex 是一个面向 Genesys Cloud 联络中心组织的 MCP 服务器与 CLI 命令行工具，让 Claude、GitHub Copilot 等 AI 助手以自然语言读取组织数据（队列、坐席、路由、Architect 流程），并对写操作执行「先出计划、人工批准再 apply」的流程。六个动作（search/describe/execute/plan/apply/status）覆盖 3,301 个 Platform API 操作，含计划过期、密钥脱敏、操作日志与只读模式等安全机制。通过 npm 安装，需 Node.js 22+；源码不公开，属专有软件。本仓库仅存放文档源码与 issue 追踪。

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

- 通过六个动作暴露 Genesys Cloud Platform API，目录含 3,301 个操作
- 写操作强制 plan→人工批准→apply，过期或资源已变的计划被拒绝
- 只读模式、密钥脱敏、apply 日志记录写入前后状态
- npm 包同时提供命令行与 MCP 服务器两种形态

## 适用场景

- 让 Claude 排查通话未接听的流程与队列原因
- 让 AI 审查 Architect 流程并列出问题点
- 通过对话为坐席分配技能或创建队列
- 把流程导出为 YAML 文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: Centrex is an MCP server (Model Context Protocol) for Genesys Cloud™. It lets Claude, GitHub Copilot and other
> L31: It works through six actions on the Genesys Cloud Platform API: `search`, `describe`, `execute`, `plan`,
> L109: Centrex signs in with an OAuth client of your org (Client Credentials grant). The agent can do only what the

## 星数曲线

```mermaid
xychart-beta
    title "KamiSama-97/centrex-docs 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f81090b8c32e` · [字段定义](../../DATASET.md)*
