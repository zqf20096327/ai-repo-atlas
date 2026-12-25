# ruol1/windows-gui-mcp

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ruol1/windows-gui-mcp) · 个人维护 · 中文 README

**给 AI agent 提供 Windows 桌面 GUI 自动化的 MCP 服务器**

以 Antigravity 插件和独立 MCP 服务器两种形式提供，向 AI agent 开放 29 个工具，覆盖 WinUI/UWP/Electron 应用、Office COM（Excel/Word/PPT）、Chrome/Edge 标签页（可选 MV3 扩展或 CDP）及无 UIA 的自绘应用。机制上采用混合感知路由（扩展/CDP→COM→UIA→OCR）、常驻 PowerShell worker 与进程内执行降低延迟，并通过多会话租约、捕获排除 HUD、Esc 中止和审计日志约束自动化行为。仅支持 Windows 10/11，依赖 Python 3.10+ 与 Pillow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个 MCP 工具，混合感知路由（CDP/COM/UIA/OCR）
- 零 GPU/零 OpenCV/零 NumPy，仅依赖 Python stdlib 与 Pillow
- 多会话 Desktop Lease、捕获排除 HUD、Esc 硬件中止与审计日志
- 可选 Chrome/Edge MV3 扩展实现免重启后台标签页控制

## 适用场景

- 让 AI agent 操作 Windows 桌面上的日常应用与 Office 文档
- 自动化控制 Chrome/Edge 后台标签页的读取、点击与填写
- 通过 MCP 客户端（Claude Desktop/Cursor 等）接入桌面自动化

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **`windows-gui`** is a production-grade Antigravity plugin and standalone MCP server that gives AI agents fast, rel
> L18: All **29 MCP tools** run with **zero GPU, zero OpenCV, zero NumPy, zero Playwright, zero Node, and zero third-party

## 星数曲线

```mermaid
xychart-beta
    title "ruol1/windows-gui-mcp 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `515391f97013` · [字段定义](../../DATASET.md)*
