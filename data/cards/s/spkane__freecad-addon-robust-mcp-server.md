# spkane/freecad-addon-robust-mcp-server

⭐ 313 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/spkane/freecad-addon-robust-mcp-server) · [官网](https://spkane.github.io/freecad-addon-robust-mcp-server/) · 个人维护

**连接 AI 助手与 FreeCAD 的 MCP 服务器与桥接工作台**

由 MCP 服务器与 FreeCAD 内运行的 MCP Bridge 工作台两部分组成：服务器将 AI 助手（Claude、Codex、Cursor 等 MCP 兼容客户端）的工具调用翻译为对 FreeCAD 内桥接的请求，桥接执行操作并返回结果。提供 150+ 工具，覆盖 Part/PartDesign/Sketcher 建模、CAM 作业与刀路、文档与宏管理，支持 socket/XML-RPC/embedded 连接模式及 GUI/headless 工作流。需要 FreeCAD 1.0.2+、Python 3.11+；桥接需配对认证，监听仅限回环，服务器默认不暴露任意 Python 执行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150+ MCP 工具：建模、CAM、文档与宏管理
- socket/XML-RPC/embedded 三种连接模式，支持 GUI 与 headless
- 桥接配对认证、监听限回环，默认不暴露任意 Python 执行
- 提供 Claude Code、Codex、Cursor 等客户端配置示例

## 适用场景

- 让 Claude Desktop 或 Cursor 辅助调试 FreeCAD 3D 模型与宏
- AI 驱动的 CAM 作业创建与刀路检查仿真
- headless 环境下通过 AI 批量操作 FreeCAD 文档

## 场景标签

 · 领域:CAD/工程设计与 AI 集成

## 证据(README 行号)

> L16: An MCP (Model Context Protocol) server that enables integration between AI assistants (Claude, GPT, and other MCP-c
> L226: The assistant starts the MCP server, which translates tool calls into requests
> L227: to the paired bridge inside FreeCAD. The bridge executes FreeCAD operations

## 星数曲线

```mermaid
xychart-beta
    title "spkane/freecad-addon-robust-mcp-server 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 277 --> 316
    line [280, 281, 282, 283, 284, 286, 289, 291, 292, 297, 300, 302, 304, 305, 306, 308, 309, 313, 313]
```

2026-11-30 280 → 2026-12-29 313（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `648125b429c7` · [字段定义](../../DATASET.md)*
