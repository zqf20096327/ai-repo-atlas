# hope1026/weppy-roblox-mcp

⭐ 96 · PowerShell · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**连接 AI agent 与 Roblox Studio 的 MCP server 与插件**

WEPPY Roblox AI Toolkit 由 MCP Server 与 Roblox Studio 插件组成，通过 MCP 协议让外部 AI agent 直接在 Studio 内创建和修改实例、脚本、属性、地形、光照与资产，变更即时反映在 Studio 与 dashboard 中。支持最多五个 Studio 窗口按 Studio ID 路由的多 Place 协作；资产流程覆盖图片生成、经 Roblox Open Cloud 上传并把返回的 URI 应用到 Studio 属性；提供本地镜像的项目同步与冲突审查。默认同步关闭，删除操作需额外 opt-in。要求 Node.js 22+、Roblox Studio、Windows 10+ 或 macOS 12+。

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

- MCP server 让 AI agent 直接操作 Studio 内脚本、实例、地形、光照等
- 最多五个 Studio 窗口按 Studio ID 路由的多 Place 工作流
- 资产生成→本地 Asset Library→Roblox Open Cloud 上传→应用到属性
- 本地镜像同步与 Studio/本地冲突审查，删除需额外 opt-in

## 适用场景

- 用自然语言让 AI 在 Studio 里搭建场景、写脚本、生成地形
- 一次请求同时更新多个 Place（大厅/商店/教程等）
- 生成图标或贴图并直接上传应用到 Studio 中的属性
- 本地脚本与 Studio 工程之间做可审查的双向同步

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L66: > Any MCP-compatible AI client works. The server command is `npx -y @weppy/roblox-mcp@latest`.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `28968d1e048d` · [字段定义](../../DATASET.md)*
