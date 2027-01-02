# AiMiDi/pmxeditor-mcp

⭐ 3 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AiMiDi/pmxeditor-mcp) · 个人维护 · 中文 README

**给 PmxEditor 用户提供 MCP/CLI 桥接，让 AI 代理操作建模流程**

面向 PmxEditor 的桥接插件组合：一个 C# .NET 4.8 原生插件（PmxAgentBridge.dll）通过本地端口提供经认证的 RPC 服务，配 Node.js/TypeScript 实现的 MCP 服务器与 CLI（mcp-cli）。它将 19 个域、200 项 PmxEditor 操作折叠为 8 个 MCP 工具，按需发现参数 schema 以控制上下文体积；提供 Direct3D9 视口截取与四视图图、L0–L3 离线 PMX 2.0/2.1 查询引擎（无需启动 PmxEditor）、多 PmxEditor 窗口会话路由，以及第三方插件 UI 自动化。运行环境限定 Windows 与 PmxEditor 0.2.5.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 域 / 200 操作折叠为 8 个 MCP 工具，支持 pe_batch 多步管线与原子撤销
- Direct3D9 视口截取，窗口被遮挡时仍可用，输出四视图 turnaround 图
- 零依赖二进制 PMX 2.0/2.1 解析器，支持离线查询与 55+ 项诊断
- 多实例会话路由（端口 19840..19859），按端口/PID/模型名选择目标窗口

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端通过代理编辑 MMD 模型的骨骼、材质、表情
- 不打开 PmxEditor，离线检查 .pmx 文件的权重、物理与贴图缺失问题
- 批量执行建模操作流水线并自动截取四视图预览图

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source **MCP (Model Context Protocol)** & **CLI** bridge plugin for **PmxEditor**, combining a native C# `.N
> L13: `pmxeditor-mcp` exposes PmxEditor to AI agents and command-line workflows without bloating LLM context:
> L16: - **19 Domains / 200 Operations Folded into 8 MCP Tools**: All 200 PmxEditor operations are folded into 8 compact M

## 星数曲线

```mermaid
xychart-beta
    title "AiMiDi/pmxeditor-mcp 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `62a857ae5a22` · [字段定义](../../DATASET.md)*
