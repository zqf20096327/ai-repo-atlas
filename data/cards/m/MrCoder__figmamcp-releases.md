# MrCoder/figmamcp-releases

⭐ 3 · 推送 2026-12-22 · [GitHub](https://github.com/MrCoder/figmamcp-releases) · [官网](https://figmamcp.dev) · 个人维护

**Mac 本地 MCP 服务器+Figma 插件，让 AI 读写打开的 Figma 文件**

一款免费 Mac 应用，包含本地 MCP 服务器与 Figma 桌面插件，使 Claude Code、Codex、Cursor 等编程 Agent 能读取并编辑当前打开的 Figma 文件。工作原理是通过 Figma Plugin API 在本机通信，不调用 Figma 托管 MCP 服务，无需 Figma API token。应用自动安装插件并连接 MCP，提供图层读取、导出、创建/编辑、设计系统管理能力，并附 5 个 AI 技能文件（spec 转帧、重命名、交接笔记、设计 QA、基础规则）。要求 macOS 14+、Figma 桌面版与 Claude Code 或 Codex。源码另存于 MrCoder/figmamcp（MIT），本仓库托管下载与 issue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器+插件，无需 Figma API token 与调用配额
- 读取页面/图层/样式/变量/组件/原型交互，导出图像供 AI 自检
- 创建与编辑 frame、文本、SVG、auto layout 及设计系统变量绑定
- 内置 5 个 AI 技能文件与安全机制（精确目标层、只读开关、并发会话互斥）

## 适用场景

- 让 Claude Code 按文字 spec 生成带命名图层的 Figma 界面帧
- AI 批量重命名图层、补写交接注释与标注
- 按评分 rubric 让 AI 自动迭代修复设计稿薄弱项
- 将设计系统样式与变量交给 Agent 统一管理

## 场景标签

 · 领域:设计工具/AI Agent 集成

## 证据(README 行号)

> L3: **Let Claude Code or Codex read and edit the Figma file you already have open.** A free Mac app with a local MCP ser
> L15: FigmaMCP works through Figma's Plugin API on your own machine. It makes no calls to Figma's hosted MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "MrCoder/figmamcp-releases 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `80fe7dfd6748` · [字段定义](../../DATASET.md)*
