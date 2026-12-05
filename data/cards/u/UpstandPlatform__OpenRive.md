# UpstandPlatform/OpenRive

⭐ 110 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/UpstandPlatform/OpenRive) · [官网](https://openrive.upstand.dev) · 组织维护

**面向开发者的开源 Rive 动画编辑器，附带 CLI 与 MCP 服务器**

开源、本地优先的 Rive (.riv) 动画工具套件：编辑器支持矢量设计、时间轴动画、状态机与数据绑定，可导出运行于 Web、React、Flutter、iOS、Android 及游戏引擎的 .riv 文件。运行形态包括 Web/Desktop 应用、终端 UI/CLI、42 工具的 MCP 服务器（供 Claude Code、Cursor 等代理程序化生成与检查 .riv），以及支持角色权限与 Docker 部署的自托管团队实例。运行需 Bun 1.4+，内嵌 PostgreSQL，无需强制账号或云同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读写器由 rive-runtime 类型定义生成，通过 437 个官方运行时测试文件校验，与官方 .riv 格式字节级兼容
- 42 工具 MCP 服务器与 agent skills，供 Claude Code、Cursor 等程序化生成/检查 .riv
- 本地优先：内嵌 PostgreSQL 存储，无需账号、遥测或云同步；支持 Docker 自托管（amd64/arm64）
- 提供 Web/Desktop、CLI、MCP 多种使用形态，桌面端有预编译安装包

## 适用场景

- 设计可在多平台原生运行的矢量动画与交互式 UI 状态机
- 让 AI agent 通过 MCP/CLI 批量生成或校验 .riv 动画
- 自托管共享实例供团队协作编辑（Admin/Editor/Viewer 角色）
- 在 CI 流水线中 headlessly 校验与导出 .riv 文件

## 场景标签

 · 领域:设计/开发工具

## 证据(README 行号)

> L3:  An open-source, local-first editor, CLI, and MCP server for Rive (<code>.riv</code>) animations.
> L34: * **Multi-Surface Workflow:** Edit visually in the Web or Desktop app (macOS, Windows, Linux), automate via the Ter
> L55: OpenRive ships with a **42-tool Model Context Protocol (MCP) server** and agent skills so Claude Code, Cursor, or c

## 星数曲线

```mermaid
xychart-beta
    title "UpstandPlatform/OpenRive 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 42 --> 116
    line [63, 48, 70, 78, 79, 80, 83, 84, 85, 86, 88, 91, 94, 98, 99, 101, 105, 108, 110, 110]
```

2026-11-02 63 → 2026-12-05 110（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e90431e3e58b` · [字段定义](../../DATASET.md)*
