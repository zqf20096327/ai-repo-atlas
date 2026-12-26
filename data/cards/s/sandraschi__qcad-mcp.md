# sandraschi/qcad-mcp

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sandraschi/qcad-mcp) · 个人维护

**让 AI 助手通过 MCP 工具操作建筑 CAD 文件的本地服务**

基于 FastMCP 3.4 的 MCP 服务器加 Web 面板：通过 ezdxf 引擎解析 DXF/DWG，提供 12 个 MCP 工具与 40 条 REST 路由，覆盖 3D 拉伸、房间分析、图纸尺寸标注、块库检索、AutoLISP 转译及自然语言生成户型等操作；附带持久化文件仓库（CRUD REST API）与约 22 个页面（对话、演示、批量、管线向导）。面向需要让 AI 程序化处理建筑平面图的开发者与建筑师。QCAD Pro 为可选组件，仅 DWG 转换、脚本与原生渲染需要；安装包仅提供 Windows 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 MCP 工具（8 个聚合工具 + 4 个 Prefab 卡片）处理 DXF
- DXF→STL 拉伸、房间分析、自动标注、BIM (IFC) 数据导出
- 持久化 CAD 文件仓库带完整 REST CRUD 与 SVG 预览
- 通过 Ollama 提供内置 CAD 对话页与 agentic 多步工作流

## 适用场景

- 让 Claude Desktop 等 MCP 客户端读写和分析我的建筑图纸
- 把 DXF 平面图批量转成 STL 用于 Resonite/Unity3D
- 用自然语言生成户型草图并导出 SVG

## 场景标签

 · 领域:建筑 CAD 自动化/MCP 工具服务

## 证据(README 行号)

> L9: **AI-driven 2D CAD automation — DXF/DWG parsing, 3D extrusion, persistent file depot, room analysis, and full CRUD m
> L42: |`plan_ai`|MUTATE|`generate` (NL floor plan), `agentic` (NL workflow), `transpile` (AutoLISP), `sampling` (host LLM
> L52: `qcad-mcp` works completely standalone. You can optionally connect it with companion servers in the `sandraschi` fl

## 星数曲线

```mermaid
xychart-beta
    title "sandraschi/qcad-mcp 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 17 --> 22
    line [19, 18, 19, 20, 21, 21]
```

2026-11-27 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `aae4d6d641ab` · [字段定义](../../DATASET.md)*
