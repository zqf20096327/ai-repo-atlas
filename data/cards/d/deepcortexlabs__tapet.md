# deepcortexlabs/tapet

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/deepcortexlabs/tapet) · [官网](https://deepcortexlabs.github.io/tapet/) · 组织维护

**AI agent 经 MCP 填充实时日志/图表/地图的本地可视化窗口**

tapet 是一个供 AI agent 驱动的桌面窗口：agent 通过 MCP 工具创建和排布面板，再用 shell 管道把命令输出直接送入面板，数据不经过 agent 上下文，因此海量日志或大查询结果不占用 token。支持日志、表格、Markdown 文档、时间序列/Vega-Lite 图表、最高百万节点的图、GeoJSON 地图、仪表盘与沙箱自定义视图。可选的 smart trait 用配置的 LLM 生成滚动摘要。需 Node 24+，从仓库检出以 pnpm 构建，尚未发布 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 传控制、shell 管道传数据，数据不占用 agent 上下文
- 8 类视图：log/table/document/gauge/chart/graph/map/custom
- smart trait 可选 LLM 摘要，支持 Anthropic/OpenAI/Google 与每日 token 上限
- 仅监听 localhost 并按会话使用 token

## 适用场景

- 让编码 agent 把 watch 模式的测试失败常驻屏幕展示
- 实时可视化查询结果、服务调用图或延迟曲线
- 把部署期间持续变化的指标画成图表而不刷爆聊天记录

## 场景标签

 · 领域:开发者工具/agent 可视化

## 证据(README 行号)

> L11: tapet is a window your AI agent fills with live views of your work: logs, tables, charts, graphs, maps and reports.
> L37: The agent controls the tapet window over MCP. Its shell pipes command output straight into a panel, so the data nev
> L74: Then add the MCP server to your agent. In Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "deepcortexlabs/tapet 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4ace311dd394` · [字段定义](../../DATASET.md)*
