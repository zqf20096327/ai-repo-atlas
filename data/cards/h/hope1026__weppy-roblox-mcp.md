# hope1026/weppy-roblox-mcp

⭐ 86 · PowerShell · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**把 Claude/Codex 等 AI agent 接入 Roblox Studio 的 MCP 服务器与插件**

由 MCP Server 与 Roblox Studio 插件组成的工具包：通过 MCP 协议把外部 AI 应用连接到 Studio，使 AI 能直接创建/修改实例、脚本、属性、地形、光照、音频与动画。支持最多五个 Studio 窗口按 ID 路由的多 Place 协作、经 Roblox Open Cloud 上传生成图片的素材流程、本地镜像与双向变更审查的项目同步、Luau 语法校验，以及 Dashboard 连接可视化。提供一行安装脚本、网页安装器与手动注册方式；同步默认关闭、Basic/Pro 分层提供部分功能。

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

- MCP 工具使 AI 直接在 Studio 内执行脚本、地形、光照、素材等操作
- 最多五个 Studio 窗口接入一个 MCP 服务器，按 Studio ID 路由请求
- 素材流程：生成图片→本地素材库→Open Cloud 上传→应用到 Studio 属性
- 本地镜像项目同步与双向变更/冲突审查，附 Luau 语法校验

## 适用场景

- 用自然语言让 AI 在 Roblox Studio 里搭建地形、放置生成点
- 一个请求同时更新 Lobby、Game、Shop 等多个 Place
- 生成图标/贴图并直接上传应用到 Studio 界面
- 在应用到 Studio 前审查本地代码改动与冲突

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L72: The **WEPPY Roblox AI Toolkit** connects to every supported AI app through the **WEPPY MCP Server**. Claude Code, C

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 15 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28"]
    y-axis "stars" 67 --> 87
    line [68, 69, 70, 72, 68, 75, 76, 77, 78, 79, 82, 83, 84, 86, 86]
```

2026-10-26 68 → 2026-11-28 86（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7c2554fd42b5` · [字段定义](../../DATASET.md)*
