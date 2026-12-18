# hope1026/weppy-roblox-mcp

⭐ 96 · PowerShell · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**将 AI 编码代理接入 Roblox Studio 的 MCP 服务器与插件**

包含 WEPPY MCP Server 与 Roblox Studio 插件两部分：MCP 服务器把 Claude Code、Codex、Gemini、Antigravity 等 AI 应用连接到 Studio，AI 可直接创建和修改实例、脚本、属性、地形、光照、音频与动画；插件提供 Studio 实时控制。支持最多五个 Studio 窗口按 Studio ID 路由的多 Place 协作、图片资产生成后经 Roblox Open Cloud 上传并应用、本地项目镜像与双向同步（多种同步方向与冲突审查），以及 Luau 语法校验。同步默认关闭，Basic 与 Pro 提供不同同步工作流。要求 Node.js 22+ 与 Roblox Studio。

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

- MCP 服务器支持 Claude Code、Claude Desktop、Codex、Gemini CLI、Antigravity、Grok 等客户端的自动注册
- 多 Place 协作：最多五个 Studio 窗口接入一个 MCP 服务器，按 Studio ID 路由
- 资产工作流：生成图片、经 Roblox Open Cloud 上传、将返回的 URI 应用到 Studio 属性
- 本地项目镜像同步，支持 Studio First/双向审查等多种方向与冲突对比

## 适用场景

- 用自然语言让 AI 在 Roblox Studio 中直接搭建场景、地形与脚本
- 一个体验拆分在多个 Place 时一次请求更新多个 Studio 窗口
- 生成图标/贴图并自动上传应用到游戏界面
- 保持本地代码与 Studio 工程双向同步并人工审查变更

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L47: Automatic **WEPPY MCP Server** registration supports Claude Code, Claude Desktop, Grok Build (Cursor), Grok CLI, Co

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 81 --> 97
    line [82, 83, 84, 86, 89, 90, 91, 95, 96, 96]
```

2026-11-19 82 → 2026-12-18 96（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `03b9964a29ae` · [字段定义](../../DATASET.md)*
