# XenolithEngine/xenolith-graph

⭐ 10 · TypeScript · MIT · 推送 2026-10-22 · [GitHub](https://github.com/XenolithEngine/xenolith-graph) · [官网](https://xenolithengine.github.io/xenolith-graph/) · 组织维护

**AI 原生可嵌入 Web 节点图编辑器，支持 Agent 经 MCP 建图**

面向 Web 的可嵌入节点图编辑器：类型化 Blueprint 引脚、宏与实时模板、节点内控件、主题可运行时切换、六个框架适配包（React/Vue 3/Svelte/Solid/Angular/Web Components）。内置 MCP 服务器（26 个工具、3 个资源），Claude Desktop 或 Cursor 可通过 localhost bridge 直接构建图；提供 propose 模式，Agent 修改先入队、经人工批准后作为单个可撤销事务落地。v0.7 BETA，API 尚未冻结，建议锁定精确版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器，26 个工具 + 3 个资源，Claude Desktop/Cursor 可直接建图
- propose 模式：Agent 修改入队审批，整批作为一个可撤销事务落地
- Blueprint 式类型化引脚、宏、实时模板、节点内声明式控件
- React/Vue/Svelte/Solid/Angular/Web Components 六个框架适配包

## 适用场景

- 在 React 或 Vue 应用中嵌入节点图编辑器
- 用 Claude Desktop 或 Cursor 通过 MCP 工具构建工作流图
- 构建 AI 工作流搭建工具或可视化调试器
- 导入 ComfyUI 工作流并导出整图 PNG/JPEG

## 场景标签

 · 领域:前端可视化编辑器/开发工具

## 证据(README 行号)

> L14: An embeddable, drop-in node-graph editor for the web with a polished design system inside the package — typed Bluep
> L82: - **AI-native via MCP.** Ships its own Model Context Protocol server (`@xenolithengine/graph-mcp-server`). Start th

## 星数曲线

```mermaid
xychart-beta
    title "XenolithEngine/xenolith-graph 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-10-18 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `99e0a1cd5b57` · [字段定义](../../DATASET.md)*
