# microsoft/work-iq

⭐ 1,093 · PowerShell · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/work-iq) · 组织维护

**连接 AI 助手与 Microsoft 365 数据的 MCP Server 与 CLI**

Microsoft Work IQ 的官方插件集合与工具集：提供托管 MCP 端点插件（workiq）、独立 Node.js CLI（@microsoft/workiq）及生产力洞察等插件，将 AI 助手接入 Microsoft 365 的邮件、会议、文档、Teams、人员数据。使用前需租户管理员同意权限并配置租户计费；独立 CLI 需 Node.js 18+，可选 Files CLI 需 Node.js 20+。支持 GitHub Copilot CLI 插件安装、npm 全局安装、npx 直接运行及作为 MCP server 接入 IDE。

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

- 托管 MCP 端点插件，无需本地 Node.js 运行时
- workiq CLI 提供 ask / mcp / version 命令，支持 stdio MCP server
- 查询邮件、会议、文档、Teams、人员五类 Microsoft 365 数据
- 支持 win/linux/osx 的 x64 与 arm64 六种平台

## 适用场景

- 在 GitHub Copilot CLI 中用自然语言查询本周会议与邮件
- 把 WorkIQ 作为 MCP server 接入 VS Code 等编码代理
- 汇总 Teams 频道消息与查找近期处理过的文档
- 以只读插件获取邮件分诊、会议成本等生产力洞察

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Extend the power of agents with Work IQ plugins — MCP server, skills, and tools that connect AI assistants to your M
> L15: The `workiq` plugin connects to a hosted MCP endpoint; it does not need a local
> L133: |`workiq mcp`|Start MCP stdio server for agent communication|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/work-iq 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1069 --> 1096
    line [1071, 1073, 1074, 1075, 1076, 1077, 1079, 1080, 1084, 1086, 1088, 1089, 1090, 1091, 1092, 1091, 1093, 1094, 1094]
```

2026-12-03 1,071 → 2027-01-02 1,094（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6e8ffde4ddcf` · [字段定义](../../DATASET.md)*
