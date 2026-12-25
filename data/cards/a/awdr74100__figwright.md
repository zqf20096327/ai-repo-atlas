# awdr74100/figwright

⭐ 1,812 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/awdr74100/figwright) · 个人维护

**双向 Figma MCP 服务器：读设计生成代码、写画布落地设计**

Figwright 通过本地 WebSocket 中继连接 MCP 服务器与 Figma 插件，使 Claude Code、Cursor、Codex 等 MCP 客户端能读写 Figma 文件：读取方向将选中图层转为适配用户技术栈的代码，写入方向直接创建/编辑画布上的框架、组件、变量与样式，共 147 个工具。全部进程在本机运行，无需付费 Dev Mode 席位。要求 Node.js 20.19+/22.12+ 与 Figma 桌面端导入插件，服务器经 npx 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 147 个 MCP 工具覆盖画布读取与写入
- 框架感知代码生成：复用项目已有组件、token 与图标
- 本地运行：服务器、中继与插件均在本机，设计数据不出本机
- 多个 agent 可各自认领打开的 Figma 文件并行工作

## 适用场景

- 把 Figma 选中图层直接转成 React 等框架组件代码
- 让 agent 依据代码或描述在 Figma 画布上搭建页面
- 免费版 Figma 用户无需 Dev Mode 席位接入 MCP 工作流
- 用 design_diff 对照基线只更新受影响的代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: Figwright connects an **MCP server** to a **Figma plugin** over a local WebSocket relay, so an AI agent (Claude Cod
> L149: Your MCP client launches the `@figwright/mcp` server and talks to it over stdio. The server relays each tool call 

## 星数曲线

```mermaid
xychart-beta
    title "awdr74100/figwright 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1528 --> 1837
    line [1553, 1564, 1582, 1586, 1595, 1608, 1621, 1638, 1653, 1657, 1663, 1670, 1689, 1698, 1703, 1706, 1716, 1732, 1743, 1759, 1770, 1774, 1776, 1787, 1793, 1804, 1812]
```

2026-11-26 1,553 → 2026-12-25 1,812（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b82b8235f3c4` · [字段定义](../../DATASET.md)*
