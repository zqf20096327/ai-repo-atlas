# microsoft/agent365-skills

⭐ 58 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/agent365-skills) · 组织维护

**为开发者把自家 agent 接入 Microsoft Agent 365 的 AI coding skills 包**

微软发布的 Agent 365 技能与 MCP 配置合集，覆盖完整接入生命周期：将 agent 转为拥有 M365 身份的 AI Teammate、注册 Blueprint、接入 WorkIQ MCP 服务器（邮件/日历/Teams/SharePoint 等工具）、插桩可观测性、校验 A365 遥测代码及本地测试。提供 8 个 skill，支持 Claude Code 插件市场、GitHub Copilot CLI（gh skill）、VS Code agent mode（.agents/skills/ 开放标准）三种安装路径。依赖 Agent 365 租户、a365 CLI 与 Azure CLI，租户需管理员一次性执行 app registration。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 skill 覆盖注册、AI Teammate 转换、WorkIQ MCP、可观测性全流程
- 支持 Claude Code 插件市场与 gh skill add 两种安装方式
- 本地 .local.json 检测缓存避免重复探测，节省 LLM 轮次与 token
- 所有变更前显示 dry-run 预览，a365 setup all 幂等可重跑

## 适用场景

- 把已有 Node.js/.NET/Python agent 发布到 Teams 并获得 M365 身份
- 为 agent 添加邮件、日历、SharePoint 等 WorkIQ 工具
- 为接入 Agent 365 的 agent 插桩 OpenTelemetry 可观测性
- 本地运行 AgentsPlayground 测试 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Agent skills and MCP configuration for Microsoft Agent 365 — works with Claude Code and GitHub Copilot. Skills cover
> L130: An **AI Teammate** is an agent with a first-class M365 identity. It has an Agentic User with a UPN, mailbox, and p
> L200: Adds pre-built Microsoft 365 integration tools to your agent. Runs `a365 develop list-available`

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent365-skills 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-12-07", "2026-12-08"]
    y-axis "stars" 49 --> 59
    line [50, 51, 52, 53, 54, 55, 56, 57, 58, 58]
```

2026-11-07 50 → 2026-12-08 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c6645c36ed6` · [字段定义](../../DATASET.md)*
