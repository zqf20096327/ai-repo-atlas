# KyuRish/mcp-dashboards

⭐ 56 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/KyuRish/mcp-dashboards) · 个人维护

**让 AI agent 与人共享项目看板并在聊天中生成图表的 MCP 服务器**

一个本地运行的 MCP 服务器，提供两类工具：多 agent 共享的项目看板（agent 认领工单、提交前后截图等证据、互相交接与审查，人最终批准）和聊天内图表（服务器按固定模板绘制 26 种图表、21 主题、KPI 卡与流程图，点击图表点可回传为提问）。默认禁止 agent 完成或删除工单。数据存本机文件，仅监听本机，Node.js 20+，通过 npm 安装，支持 Claude Desktop/Code、VS Code 等客户端。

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

- agent 认领工单并提交证据，另一 AI 先审、人再批准的服务器端强制流程
- AI 传数据、服务器按固定模板绘制 26 种图表与流程图，AI 不写图表代码
- 点击图表数据点回传为下一个问题，支持 API 定时刷新实时数据
- 导出幻灯片/A4 尺寸图片与 CSV 表格

## 适用场景

- 同时运行多个 AI agent 时在看板上跟踪谁在做哪项工作
- 在对话中直接生成可交互的业务数据图表和仪表盘
- 要求 agent 的'完成'必须附上前后对比证据后再批准

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L5: A project board your AI agents and you share, and live charts and dashboards right inside your chat. One MCP server,
> L122: - It does not start or run your agents. They connect to it.

## 星数曲线

```mermaid
xychart-beta
    title "KyuRish/mcp-dashboards 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-12-02 54 → 2026-12-31 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a03279d09afa` · [字段定义](../../DATASET.md)*
