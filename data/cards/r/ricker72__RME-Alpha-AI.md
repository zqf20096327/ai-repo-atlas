# ricker72/RME-Alpha-AI

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ricker72/RME-Alpha-AI) · [官网](https://ricker72.github.io/) · 个人维护

**OpenTibia 的 AI 地图编辑器：语义规划与本地辅助制图**

实验性 OpenTibia 地图编辑器，将 Remere's Map Editor 工作流与本地语义规划系统结合：导入/导出 OTBM 地图，直接读取官方客户端 appearances-.dat 与 sprites-.bmp.lzma 文件做视觉校验，通过本地知识库加可选 LLM 提供方规划生物群系、房屋、刷怪点与任务。通过安全本地 MCP 服务器向外部 AI agent 暴露受控编辑操作，默认全部本地运行，仅显式配置 AI 提供方或更新检查时联网。当前为 Alpha 阶段，README 提示备份生产地图并在部署前校验导出文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 打开/编辑/导出 OTBM 地图，保持 Remere's Map Editor 工作流与视觉一致性
- 本地语义规划：生物群系、聚落、房屋、刷怪点、任务，无需默认外发地图数据
- 直接读取官方客户端 appearances 与 sprites 文件做视觉校验
- 本地 MCP 服务器向兼容外部 AI agent 暴露受控编辑操作

## 适用场景

- 为 OpenTibia 服务器制作与编辑 OTBM 地图
- 用 AI 规划生物群系、房屋与任务布局
- 通过 MCP 让外部 AI agent 自动化编辑器操作
- 对照官方客户端素材校验生成内容的渲染效果

## 场景标签

 · 领域:游戏开发/工具

## 证据(README 行号)

> L65: <pre><code>RME Alpha AI is an experimental OpenTibia map editor that combines the familiar Remere's Map Editor work
> L108:  🔌 MCP server
> L131: • Optional OpenAI-compatible or Ollama-backed assistance.

## 星数曲线

```mermaid
xychart-beta
    title "ricker72/RME-Alpha-AI 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-10 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f3d530ed728b` · [字段定义](../../DATASET.md)*
