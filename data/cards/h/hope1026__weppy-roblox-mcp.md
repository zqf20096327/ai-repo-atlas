# hope1026/weppy-roblox-mcp

⭐ 101 · PowerShell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**Roblox Studio 的 MCP 服务器与插件：让 AI 代理直接操控 Studio**

由 MCP Server 与 Roblox Studio 插件两部分组成：MCP 服务器把外部 AI 代理接入 Studio，AI 可直接创建和修改实例、脚本、属性、地形、光照、资产、音频与动画，变更即时反映在 Studio 与仪表盘；支持最多五个 Studio 窗口按 Studio ID 路由的多 Place 协作、通过 Roblox Open Cloud 上传生成图像并应用到 Place、项目本地镜像与双向同步、自动化试玩测试。提供一条式安装脚本自动注册到支持的 AI 客户端，任意 MCP 兼容客户端也可手动配置。要求 Node.js 22+、Roblox Studio、Windows 10+ 或 macOS 12+；部分功能（Pro）为付费层级。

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

- AI 通过 MCP 直接在 Studio 中创建/修改脚本、实例、地形、光照、资产
- 最多五个 Studio 窗口按 Studio ID 路由的多 Place 协作
- 生成图像经 Roblox Open Cloud 上传并应用到 Studio 属性
- 项目本地镜像双向同步与仪表盘连接状态可视化

## 适用场景

- 用 Claude Code 或 Cursor 以自然语言在 Studio 中搭建地图与玩法
- 多个 Place（大厅/商店/教程）一次性批量更新
- 生成图标/贴图并直接上传应用到游戏内
- 让 AI 读取完整项目上下文后再改动并人工审核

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88 --> 102
    line [89, 90, 91, 95, 96, 98, 99, 100, 101, 101]
```

2026-12-04 89 → 2027-01-02 101（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `79ba10c2b192` · [字段定义](../../DATASET.md)*
