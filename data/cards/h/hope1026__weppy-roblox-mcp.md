# hope1026/weppy-roblox-mcp

⭐ 86 · PowerShell · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/hope1026/weppy-roblox-mcp) · [官网](https://weppyai.com) · 个人维护

**把 Claude Code/Cursor 等 AI 客户端接入 Roblox Studio 的 MCP 工具包**

由 WEPPY MCP Server 与 Roblox Studio 插件组成的工具包：将 AI 客户端接入 Studio，使 AI 可直接创建和修改实例、脚本、属性、地形、光照、音频与动画，并即时反映在 Studio 中。支持最多五个 Studio 窗口按 Studio ID 路由任务、素材生成后经 Roblox Open Cloud 上传并回填 URI、本地镜像与 Studio 双向同步（含冲突审阅）、Luau 语法校验。通过一行脚本安装，自动注册到支持的 AI 应用；同步功能与多 Place 支持分 Basic/Pro 档。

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

- MCP 工具使 AI 直接在 Studio 内执行脚本、实例、地形、光照、素材等操作
- 最多五个 Studio 窗口接入一个 MCP server，按 Studio ID 路由请求
- 素材生成→Asset Library→Open Cloud 上传→回填 asset URI 的完整流程
- Luau 语法校验与本地/Studio 双向同步审阅

## 适用场景

- 用自然语言让 AI 在 Roblox Studio 里搭建场景、编写脚本
- 多个 Place 分窗口开发时一次请求跨窗口更新
- 生成图标/贴图素材并直接上传应用到 Studio

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **WEPPY Roblox AI Toolkit** is a Roblox Studio AI development product. It includes the **WEPPY MCP Server** for AI
> L15: The **WEPPY MCP Server** connects AI agents to the **WEPPY Roblox Studio Plugin**. AI directly creates and modifies
> L66: > Any MCP-compatible AI client works. The server command is `npx -y @weppy/roblox-mcp@latest`.

## 星数曲线

```mermaid
xychart-beta
    title "hope1026/weppy-roblox-mcp 星数(近 15 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 67 --> 87
    line [68, 69, 70, 72, 68, 75, 76, 77, 78, 79, 82, 83, 84, 86, 86]
```

2026-10-27 68 → 2026-11-29 86（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3ac3db42ad48` · [字段定义](../../DATASET.md)*
