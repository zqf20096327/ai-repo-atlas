# hope1026/weppy-roblox-mcp

⭐ 90 · PowerShell · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**把 Claude Code 等 AI 代理接入 Roblox Studio 的 MCP 服务器与插件**

由 MCP Server 与 Roblox Studio 插件组成的开发工具：通过 MCP 协议让外部 AI 代理直接读取和修改 Studio 内的实例、脚本、属性、地形、光照、音频与动画，并提供双向项目同步、最多五个 Studio 窗口的 multi-Place 路由、资产生成与 Open Cloud 上传、Luau 语法校验、自动 playtest 与仪表盘连接视图。支持 Claude Code/Desktop、Cursor、Codex、Gemini CLI、Antigravity 等 MCP 客户端；部分工作流（五窗口、历史等）区分 Basic 与 Pro 层级。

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

- MCP 工具支持自然语言直接在 Studio 内执行脚本、地形、资产、光照等操作
- 双向同步模式（Studio First/双向评审/本地代码等）与冲突对比评审
- 最多五个 Studio 窗口按 Studio ID 路由的 multi-Place 工作流
- 资产生成→本地 Asset Library→Roblox Open Cloud 上传→应用到属性

## 适用场景

- 让 AI 代理在 Roblox Studio 里直接建场景、写脚本而无需手动粘贴代码
- 一个 Place 拆成 Lobby/Game/Shop 等多窗口时一次请求同步更新
- 生成图标贴图并自动上传 Roblox 应用到 Studio 属性
- 游戏测试前用 Luau 语法校验拦截坏脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L66: > Any MCP-compatible AI client works. The server command is `npx -y @weppy/roblox-mcp@latest`.

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 66 --> 92
    line [68, 75, 76, 77, 78, 79, 82, 83, 84, 86, 89, 90, 90]
```

2026-11-07 68 → 2026-12-07 90（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b8d7113f452b` · [字段定义](../../DATASET.md)*
