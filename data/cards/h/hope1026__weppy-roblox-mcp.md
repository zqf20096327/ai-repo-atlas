# hope1026/weppy-roblox-mcp

⭐ 86 · PowerShell · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**让 Claude Code/Cursor 等 AI agent 直接操作 Roblox Studio 的 MCP 服务器**

由 MCP 服务器与 Roblox Studio 插件组成的工具包：将外部 AI agent 接入 Studio，使其直接创建和修改实例、脚本、属性、地形、光照与资产，并通过 Roblox Open Cloud 上传图片资产。支持最多五个 Studio 窗口的多 Place 路由、本地镜像的双向同步与变更审查、Luau 语法校验。安装器自动注册到 Claude Code、Cursor、Codex、Gemini CLI 等，需要 Node.js 22+ 与 Roblox Studio。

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

- AI agent 通过 MCP 直接在 Studio 内创建/修改实例、脚本、地形、光照
- 生成图片保存到 Asset Library 并经 Roblox Open Cloud 上传应用
- 最多五个 Studio 窗口的多 Place 工作与 Studio ID 路由
- 本地镜像双向同步、变更/冲突审查与 Luau 语法校验

## 适用场景

- 用自然语言让 AI 在 Roblox Studio 里搭建场景和编写脚本
- 管理拆分在多个 Place 的 Roblox 项目并同步本地代码
- 生成图标/贴图并自动上传应用到 Studio

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L103: **Requirements:** Node.js 22+, Roblox Studio, Windows 10+ or macOS 12+

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02"]
    y-axis "stars" 67 --> 87
    line [69, 70, 72, 68, 75, 76, 77, 78, 79, 82, 83, 84, 86, 86]
```

2026-10-30 69 → 2026-12-02 86（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ff1b9fe5ed69` · [字段定义](../../DATASET.md)*
