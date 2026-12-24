# KyuRish/mcp-dashboards

⭐ 54 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/KyuRish/mcp-dashboards) · 个人维护

**MCP 服务器：让 AI 客户端内直接渲染交互式图表仪表盘**

一个通过 npm 分发的 MCP 服务器，在支持 MCP Apps 的 AI 客户端（Claude Desktop、claude.ai、ChatGPT、VS Code、Goose 等）对话中渲染交互式 HTML 图表。提供 32 个图表工具覆盖 45+ 子类型、21 个主题、4 个可视化目录、live polling 与 PPT/A4/PNG/CSV 导出；2.5.0 新增 AI 与人共享的看板（kanban）项目管理，状态存于本地 JSON 文件。HTTP 模式绑定 localhost 且自身不做鉴权，远程访问需置于带认证的代理之后。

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

- 32 个 MCP 图表工具覆盖 45+ 图表子类型与 21 个主题
- 对话内渲染交互式 HTML 图表，支持钻取、点击回传与 12x 缩放
- AI 与人共享的项目看板，基于单个本地 JSON 状态文件
- 支持 MCP Streamable HTTP 与 stdio 两种接入方式

## 适用场景

- 在 Claude Desktop 或 ChatGPT 对话中直接生成数据可视化仪表盘
- 用自然语言对比业务数据并导出 PPT/PNG 报告图表
- 让 AI agent 通过共享看板协作管理项目工单
- 定时轮询 API 做实时监控图表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26: MCP Dashboards renders interactive charts, dashboards, and KPI widgets directly inside your AI conversation. 32 cha
> L81: Works in any MCP Apps-compatible client: **Claude Desktop**, **Claude Web**, **ChatGPT**, **VS Code** (GitHub Copil

## 星数曲线

```mermaid
xychart-beta
    title "KyuRish/mcp-dashboards 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-25 54 → 2026-12-24 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `edd9d3348b2c` · [字段定义](../../DATASET.md)*
