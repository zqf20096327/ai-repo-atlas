# Asaad-Siddiqui/corel-mcp

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Asaad-Siddiqui/corel-mcp) · [官网](https://coreldraw-mcp.vercel.app) · 个人维护 · 中文 README

**给 Windows CorelDRAW 加 MCP 服务，让 AI 客户端编辑 CDR 图稿**

面向 Windows 的本地 Model Context Protocol 服务器，将 CorelDRAW 通过 COM 自动化暴露为 30 个 MCP 工具、55 个绘图操作，供 Claude Desktop、Cursor、VS Code、Codex 等客户端用自然语言创建与编辑可编辑的 CDR 图稿（标志、横幅、海报、名片、多页文档），并以 Corel 渲染的 PNG 预览做校对。要求 Windows x64、.NET Framework 4.8 与已许可的 CorelDRAW；桌面版为便携可执行文件，无需 Python，另有 Python 兼容服务器。独立项目，与 Corel 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个 MCP 工具与 55 个绘图操作，编辑原生文本、贝塞尔曲线、渐变、PowerClip、图层与页面
- 渲染 PNG 预览校对后再保存，可导出 PDF/PNG/JPEG/SVG/EPS/AI/DXF
- 便携 Windows 应用，无需安装 Python；内置 design_guide 设计指南工具
- 可在 Claude Desktop、Cursor、VS Code、Codex 中一键复制 MCP 配置接入

## 适用场景

- 用 Claude Desktop 或 Cursor 以自然语言生成 CorelDRAW 标志与海报
- 让 AI 助手修改现有 CDR 文件中的文字、字体与版式
- 批量创建多页 CDR 文档并导出多种格式

## 场景标签

`图像生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Model Context Protocol (MCP) server for CorelDRAW on Windows**. It lets AI assistants in
> L63: - Windows x64, .NET Framework 4.8 and a licensed CorelDRAW installation with COM automation. Discovery checks regis
> L117: |desktop|WPF application, local transport, MCP catalog, CorelDRAW automation and proofing|

## 星数曲线

```mermaid
xychart-beta
    title "Asaad-Siddiqui/corel-mcp 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 23
    line [20, 22, 22]
```

2026-12-31 20 → 2027-01-02 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3a6a849d0c2c` · [字段定义](../../DATASET.md)*
