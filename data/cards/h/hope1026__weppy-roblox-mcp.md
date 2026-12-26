# hope1026/weppy-roblox-mcp

⭐ 100 · PowerShell · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**把 AI 编码助手接入 Roblox Studio 的 MCP 服务器与插件**

由 MCP Server 和 Roblox Studio 插件组成的工具包：MCP 服务器将 Claude Code、Codex、Gemini CLI、Antigravity 等 AI 客户端接入 Studio，AI 可直接创建和修改实例、脚本、属性、地形、光照、音频与动画；支持最多五个 Studio 窗口按 Studio ID 路由的多 Place 工作流、图片资产生成并通过 Roblox Open Cloud 上传应用、双向项目同步（含冲突审阅）。同步默认关闭，删除 Studio 实例需额外确认。依赖 Node.js 22+ 与 Roblox Studio，支持 Windows 10+/macOS 12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 经 MCP 直接在 Studio 内操作脚本、实例、地形、光照、资产
- 最多五个 Studio 窗口接入一个 MCP 服务器，按 Studio ID 路由
- 资产生成后经 Roblox Open Cloud 上传并应用到 Studio 属性
- 双向同步支持五种模式与冲突比对审阅

## 适用场景

- 让 Claude Code 直接在 Roblox Studio 里搭场景写脚本
- 一个需求同时更新大厅、商店等多个 Place
- 生成图标/贴图并自动上传应用到 Studio
- 本地代码与 Studio 工程做受审阅的双向同步

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L47: Automatic **WEPPY MCP Server** registration supports Claude Code, Claude Desktop, Grok Build (Cursor), Grok CLI, Co

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 85 --> 101
    line [86, 89, 90, 91, 95, 96, 98, 99, 100]
```

2026-11-27 86 → 2026-12-26 100（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5e7ccd102235` · [字段定义](../../DATASET.md)*
