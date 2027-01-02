# hope1026/weppy-roblox-mcp

⭐ 102 · PowerShell · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**连接 AI agent 与 Roblox Studio 的 MCP 服务器与插件**

包含 MCP Server 与 Roblox Studio 插件两部分：MCP Server 将 AI agent 接入 Studio 插件，使 AI 直接创建和修改 Studio 内的实例、脚本、属性、地形、光照、资源、音频与动画，变更即时反映在 Studio 与仪表盘。支持最多五个 Studio 窗口按 Studio ID 路由多 Place 协作；资源流程覆盖图像生成、本地资产库保存、经 Roblox Open Cloud 上传并应用返回的 URI。提供 Pro 功能层（碰撞组检查、上传作业审核、资产版本历史等），需 Node.js 22+、Roblox Studio、Windows 10+ 或 macOS 12+。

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

- MCP Server 使 AI agent 直接读写 Studio 内实例、脚本、地形、光照等
- 最多五个 Studio 窗口接入同一 MCP 服务器，按 Studio ID 路由请求
- 图像资产生成→本地资产库→Open Cloud 上传→应用到 Studio 属性的完整流程
- 双向同步：每个 Studio 脚本对应一个可编辑本地文件，支持变更审查

## 适用场景

- 用自然语言让 AI 在 Roblox Studio 中搭建场景、地形与脚本
- 多 Place 项目（大厅/商店/教程）跨窗口批量修改
- 生成图标或贴图并自动上传应用到 Studio
- 保持游戏脚本与本地文件双向同步供 AI 使用完整项目上下文

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L66: > Any MCP-compatible AI client works. The server command is `npx -y @weppy/roblox-mcp@latest`.

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88 --> 102
    line [89, 90, 91, 95, 96, 98, 99, 100, 101, 101]
```

2026-12-04 89 → 2027-01-02 101（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `967e0dbef129` · [字段定义](../../DATASET.md)*
