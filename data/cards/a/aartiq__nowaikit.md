# aartiq/nowaikit

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aartiq/nowaikit) · [官网](https://nowaikit.com) · 组织维护

**将 Claude、Copilot 等 AI 客户端接入 ServiceNow 的 MCP 服务器**

面向 ServiceNow 的 MCP 服务器、AI 技能、SDK 与 CLI：提供 500+ 工具和 40 个 AI 技能，覆盖 ITSM、ITOM、CMDB、HRSD、CSM、Flow Designer、脚本与门户等模块。本地经 npm 安装并由向导写入 AI 客户端配置，团队可使用托管连接器按用户登录；按 ServiceNow 角色设置 personas/工具包，默认只读，写操作需逐级开启，写入留有审计日志。要求 Node.js 20+，源码以 Elastic License 2.0 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500+ 工具、40 个 AI 技能，AI 按需发现工具以降低 token 消耗
- 14 种角色 persona/工具包控制工具面（itsm、admin、developer 等）
- 默认只读，写/脚本/CMDB 变更均为 opt-in 并记录审计日志
- npm 本地安装向导配置 + mcp.nowaikit.com 托管连接器两种接入方式

## 适用场景

- 用自然语言查询和处理 ServiceNow 工单、变更与 CMDB 数据
- 让 AI 客户端在自己的 ServiceNow 权限上下文中执行运维操作
- 为不同角色（ITSM、管理员、开发者）分发定制工具集

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9: # NowAIKit: ServiceNow MCP server, AI skills, SDK and CLI
> L15: Connect Claude, Claude Code, Codex, GitHub Copilot, Grok Build (Cursor), Gemini or any MCP client to ServiceNow and
> L215: You are not tied to that team continuing: the source is available under the Elastic License 2.0, and you get **per

## 星数曲线

```mermaid
xychart-beta
    title "aartiq/nowaikit 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-11-26 18 → 2026-12-25 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2c287e2f2be3` · [字段定义](../../DATASET.md)*
